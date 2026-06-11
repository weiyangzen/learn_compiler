# Research: sources/binutils-gdb/include/opcode/pn.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/pn.h`
- GOULD PN/PowerNode counterpart to `np1.h`, with a concrete opcode table embedded in the header.
- Important symbols: `struct gld_opcode`, `gld_opcodes[]`, `numopcodes`, `endop`, and the same operand-format DSL used by the GOULD family headers.
- Integration role: direct source of assembler/disassembler opcode definitions, including memory, arithmetic, control-flow, and system instructions.
- Dependencies: none explicit beyond the operand parser implemented elsewhere.
- Risks: same structural issue as `np1.h`: non-`static` definitions in a header invite multiple-definition errors; operand comments and table ordering are part of correctness but not machine-checked; some entries appear typo-prone (`"r.xOA,X"` for `camw`).
- Study notes: compare with `np1.h`; the shared `gld_opcode` shape suggests reused parser/disassembler infrastructure with architecture-specific tables only.
