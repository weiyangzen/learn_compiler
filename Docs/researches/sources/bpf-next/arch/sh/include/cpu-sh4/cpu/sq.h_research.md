# Research: sources/bpf-next/arch/sh/include/cpu-sh4/cpu/sq.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/sq.h`
Store-queue support header: alignment constants (`SQ_SIZE`, `SQ_ALIGN`), QACR register addresses, and prototypes for `sq_remap()`, `sq_unmap()`, and `sq_flush_range()`. It depends on address-space/page headers and documents the SH4 store-queue mapping model; misuse risks unaligned writes or wrong physical remaps into the P4 store-queue window.
