# Research: sources/bpf-next/fs/xfs/xfs_xattr.c

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_xattr.c`
- Purpose: VFS xattr glue for XFS, including get/set/list operations and optional logged-xattr feature enablement.
- Important symbols: `xfs_attr_change`, `xfs_xattr_get`, `xfs_xattr_set`, `xfs_xattr_flags_to_op`, handler table `xfs_xattr_handlers`, list helpers `xfs_xattr_put_listent` / `__xfs_xattr_put_listent`, `xfs_vn_listxattr`, plus logged-xattr helpers `xfs_attr_grab_log_assist` / `xfs_attr_want_log_assist`.
- Dependencies/config: depends on xattr namespaces, `xfs_attr_*` libxfs logic, ACL integration, quota attachment, mount feature bits, and debug-only `xfs_globals.larp` path for enabling logged xattrs.
- Integration role: translates VFS xattr operations into XFS attribute transactions, sets DA args, enables special reserve-pool behavior for trusted/system/security/ACL namespaces, and filters private namespaces from listing.
- Risks: logged-xattr enablement mutates log incompat features and is guarded by filesystem capability checks; list output size accounting is manual and uses `context->count = -1` to signal `-ERANGE`; trusted namespace visibility is CAP_SYS_ADMIN-gated.
- Study notes: `xfs_attr_change` is the main policy wrapper; actual on-disk mutation is delegated to `xfs_attr_set`. ACL names are remapped during listing to system xattr names.
