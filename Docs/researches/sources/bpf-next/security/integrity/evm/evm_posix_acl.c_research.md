# Research: sources/bpf-next/security/integrity/evm/evm_posix_acl.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/evm/evm_posix_acl.c`
Purpose: tiny helper identifying POSIX ACL xattr names.

Important symbols/configuration:
- `posix_xattr_acl()` returns true for `XATTR_NAME_POSIX_ACL_ACCESS` or `XATTR_NAME_POSIX_ACL_DEFAULT`.

Dependencies:
- Uses xattr name constants from the kernel.

Integration role:
- Lets EVM treat ACL xattrs as metadata changes even though they are not `security.*` xattrs.

Risks:
- String-based matching is simple but must stay aligned with canonical ACL xattr names.

Study notes:
- This helper exists only when `CONFIG_FS_POSIX_ACL` builds the companion object.
