# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_debugfs.c

Source group: `group-001369-e7a37aec2839`
Grouped report: `Docs/researches/groups/group-001369-e7a37aec2839_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_debugfs.c`
Purpose: exposes lightweight debugfs inspection/control endpoints for KFD, including global debug views and per-process PASID files.

Important symbols/configuration:
- Global setup/teardown: `kfd_debugfs_init`, `kfd_debugfs_fini`.
- File ops: `kfd_debugfs_fops`, `kfd_debugfs_hang_hws_fops`, `kfd_debugfs_pasid_fops`.
- Commands/views created under `debugfs/kfd`: `mqds`, `hqds`, `rls`, `hang_hws`, `mem_limit`, and `proc/<pid>/pasid_<gpuid>`.
- Per-process bookkeeping: `struct debugfs_proc_entry`, global `procs` list, `kfd_debugfs_add_process`, `kfd_debugfs_remove_process`.

Dependencies:
- Linux debugfs/seq_file/usercopy APIs.
- KFD core types plus external show/control callbacks such as `kfd_debugfs_mqds_by_process`, `kfd_debugfs_hqds_by_device`, `kfd_debugfs_rls_by_device`, `kfd_debugfs_hang_hws`, `kfd_debugfs_kfd_mem_limits`.

Integration role:
- Provides operational visibility and limited manual control outside the ioctl ABI.
- Per-process directories tie visible PASIDs back to KFD process/device state, which is useful when correlating debugfs, sysfs, and hardware behavior.

Risks:
- `mem_limit` is created with write-only permissions but uses `kfd_debugfs_fops`, which has no `.write`; this visible mode/ops pairing looks inconsistent.
- `hang_hws` exposes a disruptive control path by GPU ID; it is intentionally privileged by file mode but still hazardous.
- The global `procs` list is modified in `add_process` without visible locking here, while `remove_process` takes `kfd_processes_mutex`; synchronization depends on external calling context.

Study notes:
- This file is thin glue, not the implementation of the debug views themselves.
- The per-process PASID files are the clearest concrete output: `proc/<pid>/pasid_<gpuid>` reads back `pdd->pasid`.
