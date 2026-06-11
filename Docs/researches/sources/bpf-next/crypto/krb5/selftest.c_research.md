# Research: sources/bpf-next/crypto/krb5/selftest.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/krb5/selftest.c`
Purpose: in-kernel Kerberos selftest runner covering PRF, key derivation, encryption, and MIC paths. Important symbols: `VALID`/`CHECK` mark malformed vectors vs failed computations, `load_buf()` supports hex input and `'`-prefixed literal text, and `krb5_test_one_{prf,key,enc,mic}()` exercise profile hooks like `calc_PRF`, `load_encrypt_keys`, `crypto_krb5_encrypt/decrypt`, and `crypto_krb5_get_mic/verify_mic`. Dependencies: `internal.h` test-vector structs/arrays plus crypto AEAD/shash helpers and enctype lookup via `crypto_krb5_find_enctype()`. Integration role: this is the validation harness for the Kerberos crypto profile implementation. Risks/study notes: uses a fixed 4096-byte scratch buffer with no local bound check against vector sizes; many failures collapse to `-EBADMSG`/`-EKEYREJECTED`, so exact fault source comes mostly from log messages.
