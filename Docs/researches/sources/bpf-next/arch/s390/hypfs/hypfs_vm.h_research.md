# Research: sources/bpf-next/arch/s390/hypfs/hypfs_vm.h

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/hypfs/hypfs_vm.h`
- Purpose: z/VM DIAG 2FC data structure and helper declarations.
- Important symbols: packed-like ABI structs `diag2fc_data` and `diag2fc_parm_list`, `DIAG2FC_NAME_LEN`, store/free helpers, and external `diag2fc_guest_query`.
- Dependencies/integration: consumed by both raw debugfs (`hypfs_vm.c`) and filesystem population (`hypfs_vm_fs.c`).
- Risks/study notes: structure layout is hypervisor ABI-sensitive; field naming suggests direct record serialization, not kernel-internal abstraction.
