# Research: sources/bpf-next/arch/sparc/Kbuild

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/Kbuild`
Purpose: top-level SPARC subdirectory composition. Important symbols/config: `obj-y += kernel/ mm/ math-emu/ net/ crypto/`, conditional `vdso/` on `CONFIG_SPARC64`, `subdir- += boot` for cleaning only. Dependencies: Kbuild recursion. Integration role: establishes which SPARC subsystems always build versus conditional VDSO support. Risks/study notes: `boot` is not in `obj-y`; its products are handled separately by `arch/sparc/Makefile`.
