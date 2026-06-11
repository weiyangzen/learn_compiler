# Research: sources/bpf-next/arch/m68k/68000/Makefile

Source group: `group-000752-940ba435c1c4`
Grouped report: `Docs/researches/groups/group-000752-940ba435c1c4_research.md`

## `sources/bpf-next/arch/m68k/68000/Makefile`
- Purpose: build manifest for m68k 68000-core CPU support objects.
- Important symbols/config: always builds `entry.o ints.o timers.o m68328.o head.o`; conditionally adds `romvec.o` under `CONFIG_ROM`; board/platform objects are selected by `CONFIG_DRAGEN2`, `CONFIG_UCSIMM`, and `CONFIG_UCDIMM`.
- Dependencies: Kbuild object-selection semantics and the listed config symbols.
- Integration role: controls which low-level startup/interrupt/timer/platform objects enter the 68000 arch build.
- Risks/study notes: `CONFIG_UCSIMM` and `CONFIG_UCDIMM` both map to `ucsimm.o`, so platform differentiation here depends on that one source file handling both cases.
