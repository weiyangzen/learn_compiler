# Research: sources/binutils-gdb/include/opcode/ns32k.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/ns32k.h`
- National Semiconductor 32k opcode table header with a very rich operand-string language and a fully populated in-header `ns32k_opcodes[]`.
- Important symbols: default addressing-mode macros `DEF_MODEC`/`DEF_MODEL`, `struct ns32k_opcode`, operand-language documentation (`F/L/B/W/D/A/I/Z/d/b/p/q/i/...`), `ns32k_opcodes[]`, `MAX_ARGS`, `ARG_LEN`.
- Integration role: the assembler matches mnemonics via this table, then parses operands according to the compact string format and default-mode fields; disassembler logic uses opcode size/seed and operand descriptors.
- Dependencies: controlled by feature macros like `SEQUENT_COMPATABILITY` and `NS32K_SVC_IMMED_OPERANDS`, so this header’s effective instruction set is build-config sensitive.
- Risks: the operand DSL is powerful but fragile; table entries are concrete definitions in a header, so linkage discipline matters; compatibility macros change operand semantics for specific mnemonics like `bsr` and `svc`.
- Study notes: first read the operand-language comment carefully; the table is otherwise hard to interpret. `default_args`, `default_modec`, and `default_model` are unusual and important.
