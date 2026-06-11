# Research: sources/bpf-next/security/integrity/evm/evm_secfs.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/evm/evm_secfs.c`
Purpose: securityfs control plane for EVM initialization state and optional runtime addition of protected xattrs.

Important symbols/configuration:
- `/sys/kernel/security/integrity/evm/evm`: `evm_read_key`, `evm_write_key`.
- Optional `/sys/kernel/security/integrity/evm/evm_xattrs`: `evm_read_xattrs`, `evm_write_xattrs`, compiled under `CONFIG_EVM_ADD_XATTRS`.
- `evm_init_secfs()` creates the directory, control file, symlink, and optional xattr file.

Dependencies:
- Uses securityfs, audit, capability checks, `evm_initialized` flags, and `evm_config_xattrnames`.

Integration role:
- Runtime bootstrap/UI layer for signaling key load completion, enabling HMAC mode, toggling metadata writes, and extending the protected xattr set if configured.

Risks:
- `evm_write_key()` changes global security mode; it must reject invalid flag combinations and repeated setup.
- Dynamic xattr-list extension is append-only and security-sensitive; locking/comments note readers traverse it locklessly.

Study notes:
- Writing `"."` to `evm_xattrs` locks the list and changes file mode to read-only.
- The top-level symlink exposes `securityfs` state at a legacy-friendly path.
