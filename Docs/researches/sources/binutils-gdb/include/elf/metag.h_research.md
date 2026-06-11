# Research: sources/binutils-gdb/include/elf/metag.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/metag.h`
- Purpose: Meta relocations for absolute, relative, GOT/PLT/PIC, dynamic, and TLS fixups, including older “REGxxOP” compatibility names.
- Integration role: Serves as the canonical relocation-number map for Meta ELF consumers.
- Risks/study notes: The header preserves backward-compatibility spellings and numbering; renumbering or removing “compatibility” relocs would break old objects even if newer code paths do not emit them.
