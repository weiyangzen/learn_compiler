# Research: sources/bpf-next/fs/ocfs2/filecheck.c

Source group: `group-003643-4aa65ffcfd6e`
Grouped report: `Docs/researches/groups/group-003643-4aa65ffcfd6e_research.md`

## `sources/bpf-next/fs/ocfs2/filecheck.c`
- Purpose: implements “online file check” control/reporting via sysfs, maintaining a bounded queue of inode-check/fix requests and storing their results.
- Important symbols/configuration: `ocfs2_filecheck_errs[]` maps internal result codes to strings; `struct ocfs2_filecheck_entry` tracks inode, operation type, completion, and status; `ocfs2_filecheck_attr_chk/fix/set` expose three sysfs files under a dedicated `kobject`; bounds are enforced through `OCFS2_FILECHECK_MINSIZE/MAXSIZE`.
- Dependencies: uses sysfs/kobject infrastructure, `ocfs2_iget()` with flags `OCFS2_FI_FLAG_FILECHECK_CHK/FIX`, and OCFS2 superblock-owned `osb_fc_ent`.
- Integration role: this is an administrative/debugging interface, not a hot-path IO component. It lets userspace trigger inode-level validation/repair-like checks through the inode instantiation path and inspect accumulated results.
- Risks and study notes: processing is synchronous in `store()` after queue insertion, so “queue” here is more of a bounded history plus duplicate suppression than a worker-based async engine. The list is protected by `fc_lock`, but work execution occurs after dropping it; that keeps locking simple at the cost of possible long sysfs write latency.
