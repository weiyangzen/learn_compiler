# Research: sources/bpf-next/security/integrity/evm/evm.h

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/evm/evm.h`
Purpose: shared EVM internal declarations, flags, and blob layout.

Important symbols/configuration:
- Initialization flags: `EVM_INIT_HMAC`, `EVM_INIT_X509`, `EVM_ALLOW_METADATA_WRITES`, `EVM_SIGV3_REQUIRED`, `EVM_SETUP_COMPLETE`.
- Per-inode cache: `struct evm_iint_cache` with `flags`, `evm_status`, and `metadata_inode`.
- Blob access helper: `evm_iint_inode()` offsets into `inode->i_security` using `evm_blob_sizes.lbs_inode`.
- Exported globals/prototypes: `evm_initialized`, `evm_hmac_attrs`, `evm_config_xattrnames`, crypto/update/init helpers.

Dependencies:
- Includes xattr/security headers and shared integrity definitions.

Integration role:
- Defines the ABI between EVM source files and between EVM and generic LSM blob allocation.

Risks:
- `evm_iint_inode()` assumes EVM’s blob is placed after any earlier inode security blobs; that depends on LSM blob sizing/order.

Study notes:
- The flags model separates “key loaded”, “metadata writes allowed”, and “setup complete”.
