# Research: sources/bpf-next/arch/s390/hypfs/hypfs.h

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/hypfs/hypfs.h`
- Purpose: shared declarations for hypfs debugfs/filesystem backends and hypervisor-specific providers.
- Important symbols: file mode macros, create helpers `hypfs_mkdir/create_u64/create_str`, init/exit hooks for LPAR/zVM/diag0c/sprp, `hypfs_fs_init()` wrapper, and debugfs abstraction types `hypfs_dbfs_file` / `hypfs_dbfs_data`.
- Dependencies/integration: central interface tying together debugfs data producers and filesystem creators.
- Risks/study notes: `hypfs_dbfs_file` expects provider-supplied `data_create` and `data_free`; lifetime/locking discipline is delegated to callers.
