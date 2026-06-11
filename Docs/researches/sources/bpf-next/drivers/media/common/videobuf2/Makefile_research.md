# Research: sources/bpf-next/drivers/media/common/videobuf2/Makefile

Source group: `group-002103-99d525b1c7d6`
Grouped report: `Docs/researches/groups/group-002103-99d525b1c7d6_research.md`

## `sources/bpf-next/drivers/media/common/videobuf2/Makefile`
- Purpose: maps videobuf2 Kconfig symbols to compiled objects and assembles the common core aggregate object.
- Important symbols/config: `videobuf2-common-objs := videobuf2-core.o frame_vector.o` plus conditional `vb2-trace.o` when `CONFIG_TRACEPOINTS=y`. Final outputs are `videobuf2-common.o`, `videobuf2-dma-contig.o`, `videobuf2-dma-sg.o`, `videobuf2-dvb.o`, `videobuf2-memops.o`, `videobuf2-v4l2.o`, and `videobuf2-vmalloc.o`.
- Dependencies: tied directly to the Kconfig symbols in the sibling `Kconfig`; `vb2-trace.o` is a build-time optional component guarded by tracepoint support.
- Integration role: defines the actual link composition of the videobuf2 subsystem in this subtree, especially that `frame_vector.o` is part of the core aggregate rather than a standalone module.
- Risks: comment explicitly requires alphabetical order by Kconfig name, so edits must preserve that convention. Adding a new source file to the subsystem may require touching both the aggregate `*-objs` list and an `obj-$(CONFIG_...)` line.
- Study notes: the split between aggregate object composition and symbol-to-object mapping is standard kernel build style; `frame_vector.c` is always part of `VIDEOBUF2_CORE`.
