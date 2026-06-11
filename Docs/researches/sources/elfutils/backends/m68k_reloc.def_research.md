# Research: sources/elfutils/backends/m68k_reloc.def

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/m68k_reloc.def`
Purpose: declarative m68k relocation table. Important config: covers direct, PC-relative, GOT/PLT, and TLS relocation families, with runtime entries (`COPY`, `GLOB_DAT`, `JMP_SLOT`, `RELATIVE`). Integration role: input to generated relocation support; risk/study note: all direct-width relocations are marked valid in `REL|EXEC|DYN`, so policy is permissive.
