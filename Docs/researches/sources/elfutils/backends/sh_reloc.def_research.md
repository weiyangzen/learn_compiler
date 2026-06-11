# Research: sources/elfutils/backends/sh_reloc.def

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/sh_reloc.def`
Purpose: SH relocation manifest. Important config: includes direct/relative code/data switch relocs, TLS families, GOT/PLT, and runtime relocations (`COPY`, `GLOB_DAT`, `JMP_SLOT`, `RELATIVE`). Integration role: generated relocation support for SH. Risk/study note: many relocations are linker-internal or compiler-generated (`USES`, `COUNT`, `CODE`, `DATA`, `LABEL`), so this table matters for tooling that needs to stay in sync with SH-specific relocation ecosystems.
