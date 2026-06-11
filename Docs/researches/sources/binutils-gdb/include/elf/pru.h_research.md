# Research: sources/binutils-gdb/include/elf/pru.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/pru.h`
- Purpose: TI PRU relocation numbers, including PMEM-specific forms and GNU-added diff/8-bit relocs.
- Integration role: Small ABI contract for assembler/linker; no extra flags are defined beyond the relocation namespace.
- Risks/study notes: The namespace is sparse and non-dense, with GNU extensions starting at `64`. PMEM vs generic addressing is encoded in relocation choice, so consumers must preserve memory-space distinctions.
