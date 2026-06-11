# Research: sources/bpf-next/fs/ocfs2/dlmglue.h

Source group: `group-003643-4aa65ffcfd6e`
Grouped report: `Docs/researches/groups/group-003643-4aa65ffcfd6e_research.md`

## `sources/bpf-next/fs/ocfs2/dlmglue.h`
- Purpose: public interface and data definitions for OCFS2 DLM glue.
- Important symbols/configuration: LVB wire formats are declared here: `ocfs2_meta_lvb`, `ocfs2_qinfo_lvb`, `ocfs2_orphan_scan_lvb`, `ocfs2_trim_fs_lvb`, with explicit version macros (`OCFS2_LVB_VERSION`, etc.). Lock-call flags such as `OCFS2_META_LOCK_NOQUEUE`, `OCFS2_LOCK_NONBLOCK`, and `OCFS2_META_LOCK_GETBH` shape runtime semantics.
- Dependencies: includes `dcache.h` and assumes core OCFS2 types (`ocfs2_super`, `ocfs2_lock_res`, `ocfs2_refcount_tree`, `ocfs2_mem_dqinfo`) are visible through wider include chains.
- Integration role: this is the contract consumed by callers such as `file.c`, `export.c`, quota, and other OCFS2 subsystems for lock resource initialization, inode/super/dentry/file locking, downconvert-thread wakeups, and debug object ownership.
- Risks and study notes: the header exposes many specialized entry points with subtle lock ordering expectations. The `_tracker` APIs are especially important because they are the explicit workaround for recursive cluster-locking deadlocks in VFS entry paths.
