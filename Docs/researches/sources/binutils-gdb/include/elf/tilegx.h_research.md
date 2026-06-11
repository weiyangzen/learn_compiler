# Research: sources/binutils-gdb/include/elf/tilegx.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/tilegx.h`
- Purpose: TILE-Gx relocation namespace covering standard absolute/PC-relative forms, multi-halfword immediate encodings, GOT/PLT, TLS, branch offsets, and GNU vtable relocs.
- Integration role: Relocation naming mirrors instruction field placement (`IMM16_X0_HW1_LAST_PCREL`, etc.), so this header is tightly coupled to instruction encoding and linker fixup logic.
- Risks/study notes: The namespace is large and highly structured; off-by-one or wrong-field bugs are easy because many names differ only by slot/halfword/finality. Several ranges are intentionally undefined, so code should not assume dense sequences.
