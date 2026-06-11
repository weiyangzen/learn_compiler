# Research: sources/binutils-gdb/elfcpp/tilegx.h

Source group: `group-000169-90ec7380e1b3`
Grouped report: `Docs/researches/groups/group-000169-90ec7380e1b3_research.md`

## `sources/binutils-gdb/elfcpp/tilegx.h`
- Purpose: TILE-Gx relocation-number definitions, including ISA-field-specific immediate relocations and TLS forms.
- Important symbols: `R_TILEGX_*` enum values, especially the many `IMM16_*`, `HW*`, PC-relative, GOT/PLT, TLS, IFUNC, and GNU GC entries.
- Dependencies: constant-only architecture header.
- Integration role: lets reloc-processing code map raw TILE-Gx relocation numbers to symbolic meanings; the fine-grained names reflect instruction-field patching requirements.
- Risks: relocation space is dense and highly instruction-format-specific, so misuse is easy if consumers do not also understand TILE-Gx encoding rules.
- Study notes: unlike simpler arch headers, many constants here encode both operand lane (`X0/X1/Y0/Y1`) and addressing mode, which signals tight coupling to assembler/linker fixup logic.
