# Research: sources/bpf-next/fs/ocfs2/acl.h

Source group: `group-003637-db64a674b0af`
Grouped report: `Docs/researches/groups/group-003637-db64a674b0af_research.md`

## `sources/bpf-next/fs/ocfs2/acl.h`
- Purpose: small public ACL interface for OCFS2.
- Important symbols/configuration: defines on-disk `struct ocfs2_acl_entry` (`e_tag`, `e_perm`, `e_id`) and declares the exported ACL operations `ocfs2_iop_get_acl()`, `ocfs2_iop_set_acl()`, `ocfs2_acl_chmod()`, and `ocfs2_init_acl()`.
- Dependencies/integration: includes `linux/posix_acl_xattr.h`; its prototypes tie ACL code to buffer-head, transaction, allocation-context, and inode paths elsewhere in OCFS2.
- Risks and study notes: this header carries the on-disk ACL entry layout but has no explicit size/layout assertion; if tracing ACL behavior, pair it directly with `acl.c` and the OCFS2 xattr code it calls.
