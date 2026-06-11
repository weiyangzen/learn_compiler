# Research: sources/bpf-next/scripts/sign-file.c

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/sign-file.c`
- Purpose: signs kernel module files by appending a PKCS#7/CMS signature trailer plus `struct module_signature` metadata and marker bytes.
- Important symbols: `read_private_key_pkcs11()`, `read_private_key()`, `read_x509()`, `pem_pw_cb()`, `main()` option handling for `-s/-d/-p/-k`; trailer uses `MODULE_SIGNATURE_TYPE_PKCS7` and `MODULE_SIGNATURE_MARKER`.
- Dependencies/integration: tightly coupled to OpenSSL APIs and version split (`provider` path for 3.x, `ENGINE` fallback for older releases), `ssl-common.h` error helpers, and `<linux/module_signature.h>` ABI. Supports PKCS#11 URIs and `KBUILD_SIGN_PIN`.
- Risks/study notes: in-place signing actually writes to a temp sibling then renames, which is safer, but error handling exits hard on crypto failures. OpenSSL-version behavior changes matter, especially the ML-DSA/CMS_NOATTR workaround and provider/engine availability.
