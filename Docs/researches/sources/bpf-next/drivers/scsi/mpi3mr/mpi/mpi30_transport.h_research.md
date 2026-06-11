# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_transport.h

Source group: `group-003236-c4e91708a75d`
Grouped report: `Docs/researches/groups/group-003236-c4e91708a75d_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_transport.h`
- Purpose: foundational MPI3 transport/system-interface ABI: controller MMIO register map, request/reply headers, reply descriptors, scatter-gather elements, function codes, and IOC status/loginfo values.
- Important symbols/config: `struct mpi3_sysif_registers` models the full register BAR layout; offset/mask macros define register semantics. `union mpi3_reply_descriptors_union` and `struct mpi3_*_reply_descriptor` describe completion queue entries. `union mpi3_sge_union` plus `MPI3_SGE_FLAGS_*`/EEDP macros define data movement. `MPI3_FUNCTION_*` and `MPI3_IOCSTATUS_*` are the driver’s core opcode/status vocabulary.
- Dependencies: other MPI request headers build on these common types; this file in turn depends only on kernel integer/endian types.
- Integration role: every queue post/completion path in `mpi3mr` depends on this file. It also defines the system register layout that queue setup, coalescing control, resets, diag RW, and fault handling use.
- Risks: the register struct and reply/SGE structs are ABI-critical and assume compiler layout matches hardware expectations; any drift in alignment or field interpretation is catastrophic. Reply descriptor type/phase handling is subtle and directly affects queue draining correctness.
- Study notes: start here when tracing low-level controller interaction. The most useful anchors are `mpi3_sysif_registers`, reply descriptor type macros, and the SGE flag encodings used later by BSG/NVMe paths.
