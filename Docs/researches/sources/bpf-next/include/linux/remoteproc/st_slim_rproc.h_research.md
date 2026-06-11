# Research: sources/bpf-next/include/linux/remoteproc/st_slim_rproc.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/remoteproc/st_slim_rproc.h`
Purpose: STMicroelectronics SLIM remoteproc private/public structure header. It defines memory slot counts, memory-type indices, `struct st_slim_mem`, `struct st_slim_rproc`, and allocator/release helpers. Integration role is narrower than generic remoteproc: this is a platform-specific wrapper combining rproc, memory windows, register bases, and clocks for the SLIM core driver. Risk: the structure exposes raw MMIO pointers and fixed-size arrays, so users must keep index conventions (`ST_SLIM_DMEM`, `ST_SLIM_IMEM`) aligned.
