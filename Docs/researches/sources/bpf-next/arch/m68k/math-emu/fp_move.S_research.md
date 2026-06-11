# Research: sources/bpf-next/arch/m68k/math-emu/fp_move.S

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/math-emu/fp_move.S`
Handles `fmove` from FP registers to CPU registers or memory. It decodes destination format and addressing mode, uses `fp_normalize_ext` plus the relevant conversion routine (`fp_conv_ext2long/single/short/byte/double`), and writes back through register helpers or `putuser`. Integration role is the FP-to-memory/register move path; visible limitation is packed format being unsupported and routed to `fp_ill`.
