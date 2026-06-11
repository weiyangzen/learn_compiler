# Research: sources/bpf-next/fs/xfs/xfs_pwork.h

Source group: `group-003705-b242d62215aa`
Grouped report: `Docs/researches/groups/group-003705-b242d62215aa_research.md`

## `sources/bpf-next/fs/xfs/xfs_pwork.h`
Purpose: public interface for XFS parallel work control.

Important symbols/configuration:
- `struct xfs_pwork_ctl` holds the workqueue, mount pointer, callback, waitqueue, outstanding count, and latched error.
- `struct xfs_pwork` is the per-item embedding hook.
- `xfs_pwork_ctl_want_abort` / `xfs_pwork_want_abort` expose cooperative cancellation via the latched error.
- Declares init/queue/destroy/poll helpers.

Dependencies/integration:
- Clients embed `struct xfs_pwork` inside their own work structs and pass a shared `xfs_pwork_ctl`.

Risks:
- Abort is advisory only; callers must explicitly check `want_abort`.
- `XFS_PWORK_SINGLE_THREADED` just nulls `pctl`; callers must handle that pattern correctly.

Study notes:
- Read this with the `.c` file: the header shows the cooperative-abort contract and embedding model.
