# Research: sources/bpf-next/security/integrity/evm/evm_crypto.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/evm/evm_crypto.c`
Purpose: calculates EVM HMACs or hashes over protected metadata, manages the HMAC key, and updates `security.evm`.

Important symbols/configuration:
- Key handling: `evm_set_key`, `evm_init_key`, static `evmkey[]`, `EVMKEY`.
- Crypto contexts: `init_desc()`, `hmac_tfm`, `evm_tfm[]`.
- Metadata inclusion: `hmac_add_misc()` mixes inode number/generation, UID/GID in init user namespace, mode, and optional filesystem UUID.
- Main workhorses: `evm_calc_hmac_or_hash`, `evm_calc_hmac`, `evm_calc_hash`, `evm_update_evmxattr`, `evm_init_hmac`.
- `EVM_ATTR_FSUUID` behavior is controlled via `evm_hmac_attrs`.

Dependencies:
- Uses xattr enumeration from `evm_config_xattrnames`, VFS xattr reads, shash crypto API, encrypted key payloads, and EVM inode cache.

Integration role:
- Provides the cryptographic core behind EVM verification and post-mutation xattr regeneration.

Risks:
- HMAC input set is security-critical; changes break label compatibility.
- Only filesystems in `init_user_ns` are supported for HMAC/hash calculation in visible code.
- Portable signature behavior differs from HMAC and regular digsig by excluding inode/generation and requiring IMA presence.

Study notes:
- `evm_calc_hmac_or_hash()` is the central routine; read it together with `evm_main.c` verification logic.
- Metadata-stacking support stores inode attributes into `iint->metadata_inode` when `d_real()` differs.
