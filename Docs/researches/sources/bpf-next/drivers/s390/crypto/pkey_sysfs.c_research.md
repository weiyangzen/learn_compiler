# Research: sources/bpf-next/drivers/s390/crypto/pkey_sysfs.c

Source group: `group-003159-267af2e9bdd0`
Grouped report: `Docs/researches/groups/group-003159-267af2e9bdd0_research.md`

## `sources/bpf-next/drivers/s390/crypto/pkey_sysfs.c`
- Purpose: Exposes sysfs binary attributes that synthesize new protected or secure keys on demand for multiple backends: raw protected keys, CCA data/cipher keys, and EP11 AES keys.
- Important symbols: `sys_pkey_handler_gen_key()` retries `pkey_handler_gen_key()` after `pkey_handler_request_modules()` when no handler is currently loaded. Families of helpers generate binary payloads for `protkey`, `ccadata`, `ccacipher`, and `ep11` groups. `BIN_ATTR_RO(...)` definitions fix exported blob sizes.
- Dependencies/configuration: Uses token structs and constants from `zcrypt_ccamisc.h`, `zcrypt_ep11misc.h`, and `pkey_base.h`. All generation goes through the generic pkey handler layer rather than calling specific backends directly.
- Integration role: `pkey_attr_groups[]` aggregates four attribute groups for attachment by the main pkey module. Sysfs readers get fresh key material on every read.
- Risks: Partial reads are explicitly unsupported across all binary attributes; any `off != 0` or too-small `count` returns `-EINVAL`. Some interfaces pad outputs to fixed maximum sizes, notably EP11 AES blobs to `MAXEP11AESKEYBLOBSIZE`, so consumers must parse internal token lengths rather than trust read size. The legacy-looking `protkey_aes_*_xts` helpers return two AES protected-key tokens, while `protkey_aes_xts_*` returns a single XTS token layout; callers must choose the right ABI.
- Study notes: This file is mostly ABI plumbing. The fixed exported lengths are part of the user-visible contract and are likely important for compatibility.
