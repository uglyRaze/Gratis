# Gratis
A file encryption tool using AES-256-GCM + scrypt

> **Note:** This is an educational project built to demonstrate password-based authenticated encryption with OpenSSL and a Qt6 desktop interface. It has **not** been security-audited and is not intended to protect sensitive or irreplaceable data. See [Known Limitations](#known-limitations).

---

## Why "Gratis"?

The name reflects the project's philosophy:

- No enforced password rules - you can use "1" if you want, but security is then your responsibility.
- No hidden keys, backdoors, or centralized control.
- No telemetry.

---

**Gratis** (Latin for "Free") is a Qt6-based desktop application that allows users to encrypt and decrypt `.txt` files using a password of their choice.

It emphasizes freedom, simplicity, and user control:

- No master key
- No password storage
- No cloud services
- No external dependencies beyond Qt and OpenSSL
- Full control stays with the user

---

## Features

- AES-256-GCM encryption with scrypt key derivation (OpenSSL)
- Qt6 graphical interface
- Password entry screen with a minimum length of 1 character
- Cryptographically secure password generator (32 random bytes from OpenSSL, shown as 64 hex characters)
- File selection (only `.txt` files are supported)
- Separate tabs for Encrypt / Decrypt modes
- Double encryption protection - if a file already contains `[SECURED]` at the beginning, encryption is blocked
- Cross-platform (Windows / Linux / macOS)

---

## How It Works

1. Launch the app - you are greeted with a password screen.
   - Enter any password (minimum length: 1).
   - Optionally, generate a cryptographically strong random password.
   - The password is used only for the current session and is never stored.

**[Page 1] Entrance**  
![Entrance](https://github.com/user-attachments/assets/ed9eae6e-5239-45e1-a1ab-3abed61470bb)

**[Page 1] Strong password**  
![Strong password](https://github.com/user-attachments/assets/29a9b850-78a1-4de5-96cb-eab9a09142a5)

2. After entering the password, you are taken to the main screen.
   - Select or create a `.txt` file.
   - Choose between **Encrypt** or **Decrypt** in the tabs.
   - Click the button to process the file. The file is processed **in place**.

**[Page 2] Settings**  
![Settings](https://github.com/user-attachments/assets/ed229fbb-721a-477e-bcf4-8f2e189b92ec)

**[Page 2] Encrypt mode**  
![Encrypt mode](https://github.com/user-attachments/assets/267fb3e3-121d-4e2a-b95f-c7de3358d01b)

From "Hello World!" we have (the output differs on every run, because the salt and nonce are random):  

[SECURED]d67c25a0038a45a44b1b0ec9d73da500507edf52e160923bd89b7485e3cdccfa38576a339593c126e60beb003928d416b7f4ef78d68d11ce00


**[Page 2] Decrypt mode**  
![Decrypt mode](https://github.com/user-attachments/assets/34186803-e3e2-4950-8936-5d89a7d77491)

From cipher we have again "Hello World!"

**NOTE:** File is already encrypted (starts with `[SECURED]`), encryption will be disabled to prevent double encryption.

---

## Cryptography Details

| Component | Choice |
|---|---|
| Cipher | AES-256-GCM (OpenSSL EVP API) |
| Key derivation | scrypt via `EVP_PBE_scrypt`: N = 2^14, r = 8, p = 1, 32-byte key |
| Salt | 16 random bytes, generated for every encryption (so every file gets its own key) |
| Nonce (IV) | 12 random bytes, generated for every encryption |
| Authentication tag | 16 bytes (GCM), verified before any plaintext is written back |
| Randomness | OpenSSL `RAND_bytes` |

**File format** (text, so the result stays a valid `.txt` file):

```text
[SECURED] + hex( salt[16] | nonce[12] | ciphertext | tag[16] )
```

There is no version field and the scrypt parameters are not stored in the file, so they are fixed by the code.

---

## Security Notes

- AES-256-GCM provides authenticated encryption: a wrong password or a modified file is detected and decryption fails.
- scrypt protects against brute-force attacks by being memory-hard.
- No password is stored anywhere on disk.
- If you forget your password, the data cannot be recovered.
- Weak passwords reduce security - use strong passwords for sensitive data.

---

## Known Limitations

This is a learning project, and these limitations are known and intentionally left as they are:

- **Not audited.** Do not rely on it for sensitive or irreplaceable data.
- **In-place processing.** The original file is overwritten. Keep a backup before encrypting or decrypting.
- **Plain text only.** Use ASCII / UTF-8 `.txt` files. Files containing NUL bytes (for example UTF-16 text) may be truncated after decryption, and on Windows the decrypted file may get its line endings altered.
- **No password confirmation.** The password is typed once per session; a typo makes the encrypted files unrecoverable.
- **Fixed KDF parameters.** scrypt uses N = 2^14, which is modest by current recommendations, and the parameters are not stored in the file.
- **Debug output.** The password field is written to Qt's debug output while typing. Do not run the application with a console or debugger attached when entering a real password.
- **Hex output.** Encrypted files are about twice the size of the original data.

---

## Building From Source

Requirements:

- Qt 6.x
- OpenSSL (1.1.0 or newer; 3.x recommended) with development headers
- C++17 compatible compiler
- CMake (recommended)

Basic steps:

```bash
mkdir build
cd build
cmake ..
cmake --build .
```

If CMake cannot find OpenSSL, pass its location, e.g. `-DOPENSSL_ROOT_DIR=/path/to/openssl`.

---

## Source Layout

```text
Source Code/
├── ciph.hpp / ciph.cpp          # AES-256-GCM + scrypt implementation (class ModernSecureCipher)
├── mainwindow.h / mainwindow.cpp  # Qt main window: password screen, file selection, encrypt / decrypt
├── resultdialog.h / .cpp        # Dialog showing the generated password
└── main.cpp                     # Application entry point
```

---

## Philosophy

Security should not require permission.  
Privacy should not depend on trust.  
Freedom means responsibility.

---

## License

Copyright (c) 2026 uglyRaze. All rights reserved.

The source code is published for demonstration and review purposes only. No permission is granted to use, copy, modify, or distribute this software or its source code without the author's prior written consent.
