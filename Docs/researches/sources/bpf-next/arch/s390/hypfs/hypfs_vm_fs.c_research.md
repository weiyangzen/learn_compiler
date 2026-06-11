# Research: sources/bpf-next/arch/s390/hypfs/hypfs_vm_fs.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/hypfs/hypfs_vm_fs.c`
- Purpose: converts DIAG 2FC z/VM guest records into hypfs directory structure.
- Important symbols: `hypfs_vm_create_guest()` builds per-guest dirs with `onlinetime_us`, `cpus/*`, `mem/*`, and `samples/*`; flag decoding derives `capped` and `dedicated`; `hypfs_vm_create_files()` sets `hyp/type`, physical CPU count, and iterates all guests under `systems/`.
- Dependencies/integration: consumes `diag2fc_store()` snapshot and create helpers from `hypfs.h`.
- Risks/study notes: comment notes `weight_min` is misnamed and actually holds operating CPU count; this is a user-visible semantic wart preserved for compatibility.
