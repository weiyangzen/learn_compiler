# Research: sources/bpf-next/fs/overlayfs/xattrs.c

Source group: `group-003651-1ae38aea8b5e`
Grouped report: `Docs/researches/groups/group-003651-1ae38aea8b5e_research.md`

## `sources/bpf-next/fs/overlayfs/xattrs.c`
Purpose: overlayfs xattr mediation layer, including filtering private overlay xattrs, escaping user-visible names that collide with overlay’s namespace, and copy-up-on-write behavior for xattr mutation.

- Important symbols:
  - `ovl_is_escaped_xattr()`, `ovl_is_own_xattr()`, `ovl_is_private_xattr()` classify overlay-reserved names.
  - `ovl_xattr_set()` performs lower existence probing for removals, triggers copy-up when needed, then writes/removes xattrs on upper under overlay creds.
  - `ovl_xattr_get()` forwards reads to the current real path.
  - `ovl_listxattr()` filters private overlay xattrs and unescapes escaped overlay-prefixed user xattrs before exposing them.
  - `ovl_xattr_escape_name()` prepends `overlay.` after the trusted/user prefix so user xattrs colliding with overlay’s namespace can still be stored.
  - Handler tables:
    - `ovl_own_trusted_xattr_handler`
    - `ovl_own_user_xattr_handler`
    - `ovl_other_xattr_handler`
    - `ovl_xattr_handlers()` selects trusted vs user mode by mount option.
- Dependencies:
  - Uses overlay path/copy-up/write helpers from `overlayfs.h`.
  - Built on kernel xattr handler infrastructure and VFS xattr syscalls.
- Integration role:
  - Provides the superblock xattr handlers installed in `super.c`, shaping all userspace xattr operations on overlay dentries.
- Risks:
  - Namespace escaping is subtle; incorrect filtering would either leak internal metadata or hide legitimate user xattrs.
  - `ovl_xattr_set()` can trigger copy-up as a side effect of xattr mutation.
  - `ovl_listxattr()` does in-place buffer compaction and unescaping, so length bookkeeping matters.
- Study notes:
  - The escape scheme exists specifically so “user/trusted.overlay.*” names remain usable without colliding with overlay internal xattrs.
  - Reads go to the real path; writes always converge on upper after copy-up.
