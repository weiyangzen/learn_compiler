# Research: sources/elfutils/backends/hexagon_reloc.def

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/hexagon_reloc.def`
Purpose: Hexagon relocation inventory and valid-use masks. Includes many architecture-specific encoded relocations plus TLS/GOT/PLT families.

Dependencies: `common-reloc.c` macro expansion. Integration role: data source for relocation-name lookup and validation.

Risks/study notes: many entries are marked only `REL`, including `COPY/GLOB_DAT/JMP_SLOT/RELATIVE`, which is unusual and should be treated as intentional backend policy unless proven otherwise.
