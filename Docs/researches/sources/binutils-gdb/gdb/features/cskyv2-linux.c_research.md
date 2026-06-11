# Research: sources/binutils-gdb/gdb/features/cskyv2-linux.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/cskyv2-linux.c`
Purpose: generated builder for a large C-SKY ABI v2 Linux register description spanning integer, HI/LO, FP, vector, PC, PSR, and FP control registers. Important symbols/config: union `vec128`, regnum jumps to `36`, `40`, `89`, `121`, and `127`, registers `r0`-`r31`, `fr0`-`fr15`, `vr0`-`vr15`, `pc`, `psr`, `fid/fcr/fesr`, `usp`. Dependencies/integration: compiled target description for a non-feature-sliced architecture where numbering gaps matter. Risks/study: explicit regnum anchors are crucial; this is a good example of target descriptions encoding protocol history rather than purely contiguous logical layouts.
