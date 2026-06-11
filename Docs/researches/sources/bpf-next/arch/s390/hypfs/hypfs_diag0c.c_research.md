# Research: sources/bpf-next/arch/s390/hypfs/hypfs_diag0c.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/hypfs/hypfs_diag0c.c`
- Purpose: debugfs exporter for per-CPU DIAG 0C data on z/VM.
- Important symbols: `diag0c_fn()` collects CPU-local data into per-CPU slots; `diag0c_store()` allocates a real-storage `hypfs_diag0c_data` array in `GFP_DMA`, builds CPU vector indexed by logical CPU id, and invokes `on_each_cpu`; debugfs producer `dbfs_diag0c_create()` adds TOD/header metadata.
- Dependencies/integration: active only when `machine_is_vm()`, published via `hypfs_dbfs_create_file(&dbfs_file_0c)`.
- Risks/study notes: needs 8-byte aligned real storage for the firmware call. CPU hotplug is stabilized with `cpus_read_lock()` around snapshot creation.
