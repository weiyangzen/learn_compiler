# Research: sources/elfutils/backends/arc_reloc.def

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/arc_reloc.def`
Purpose: relocation inventory for ARC with use masks for relocatable/executable/shared objects. Consumed by `common-reloc.c`.

Dependencies: relocation macro expansion. Integration role: backbone of ARC relocation-name and validity logic.

Risks/study notes: many ARC reloc names are numeric or encoding-shaped (`S21H_PCREL`, `N32_ME`), so keeping them aligned with the ABI spec matters for diagnostics and validators.
