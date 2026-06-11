# Research: sources/bpf-next/arch/arm/vfp/vfpinstr.h

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/vfp/vfpinstr.h`
- Defines ARM VFP instruction decoding masks, opcode constants, register extractors, FPSCR flag bits, and inline `fmrx`/`fmxr` helpers.
- This header is the decode contract for `vfpmodule.c`, `vfpsingle.c`, and `vfpdouble.c`. Study notes: `FOP_TO_IDX`/`FEXT_TO_IDX` compress opcode fields into dispatch-table indices, so any misunderstanding here misroutes emulation.
