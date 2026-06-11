# Research: sources/bpf-next/security/integrity/evm/evm_main.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/evm/evm_main.c`
Purpose: main EVM policy/hook implementation for protecting metadata/xattrs, verifying `security.evm`, and integrating as an LSM.

Important symbols/configuration:
- Init/config: `evm_initialized`, `evm_hmac_attrs`, `evm_init_config`, `evm_set_fixmode`, `evm_key_loaded`, `evm_hmac_disabled`, `evm_sigv3_required`.
- Verification: `evm_verify_hmac`, `evm_verifyxattr`, `evm_verify_current_integrity`.
- Protected-xattr logic: `evm_protected_xattr`, `evm_read_protected_xattrs`.
- Mutation guards: `evm_inode_setxattr`, `evm_inode_removexattr`, `evm_inode_set_acl`, `evm_inode_setattr`, `evm_protect_xattr`.
- Post-mutation updates: `evm_inode_post_setxattr`, `evm_inode_post_removexattr`, `evm_inode_post_setattr`, `evm_fix_hmac`.
- New-file and copy-up handling: `evm_inode_init_security`, `evm_post_path_mknod`, `evm_inode_copy_up_xattr`, `evm_file_release`.
- Registers many inode/file/path hooks in `evm_hooks[]`; `DEFINE_LSM(evm)` declares blob sizes and late init.

Dependencies:
- Uses EVM crypto, integrity keyrings, audit, xattr/VFS helpers, LSM hook framework, secure boot, and optional POSIX ACL support.

Integration role:
- This is the policy engine connecting metadata changes to verification status, denial rules, audit, and automatic `security.evm` maintenance.

Risks:
- Many exceptions are state- and mode-dependent: fix mode, unsupported filesystems, immutable portable signatures, missing HMAC keys, new-file markers, pseudo-filesystems.
- Verification cache in `evm_iint_cache` must be invalidated correctly on all relevant metadata/xattr changes.
- Security stance changes materially based on whether HMAC or X.509 keys are loaded and whether `EVM_ALLOW_METADATA_WRITES` is set.

Study notes:
- The core flow is: verify current integrity before mutation, deny or allow based on status, then recompute/reset `security.evm` after successful mutation.
- Portable signatures are intentionally immutable and treated differently from HMACs and regular digsigs.
