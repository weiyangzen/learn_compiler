# Research: sources/binutils-gdb/include/opcode/np1.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/np1.h`
- In-header GOULD NPL opcode table used directly by GDB-style disassembly/assembly support.
- Important symbols: `struct gld_opcode`, the full `gld_opcodes[]` definition, `numopcodes`, and `endop`.
- Integration role: unlike table-schema headers, this file ships concrete opcode data inline; `args` is a compact operand-format DSL and `length` encodes 2-byte vs 4-byte instruction length.
- Dependencies: none explicit; consumers must understand operand characters like `r`, `R`, `b`, `A`, `X`, `I`, `O`, `S`.
- Risks: `gld_opcodes`, `numopcodes`, and `endop` are non-`static` definitions in a header, which will cause multiple-definition problems if included by more than one translation unit; operand grammar is comment-documented only; table ordering is a correctness requirement for the assembler.
- Study notes: treat this as data, not API. The most important fields are `mask`, `args`, and ordering constraints.
