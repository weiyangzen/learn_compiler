# Research: sources/binutils-gdb/opcodes/xstormy16-opc.c

Source group: `group-000583-df54940b0232`
Grouped report: `Docs/researches/groups/group-000583-df54940b0232_research.md`

## `sources/binutils-gdb/opcodes/xstormy16-opc.c`
- Purpose: machine-generated xstormy16 opcode database. It defines instruction formats, concrete opcode/mnemonic entries, macro-alias entries, and assembler/disassembler hash initialization.
- Important symbols/configuration: `CGEN_IFMT` objects describe field layouts, mask widths, and fixed opcode bits for 16-bit and 32-bit forms; `xstormy16_cgen_insn_opcode_table` is the main instruction corpus; `xstormy16_cgen_macro_insn_table` and `xstormy16_cgen_macro_insn_opcode_table` model aliases like `mov`, `inc`, `dec`; `asm_hash_insn[_p]` and `dis_hash_insn[_p]` control lookup; `xstormy16_cgen_init_opcode_table` allocates macro `CGEN_INSN`s, builds regexes, and installs hash/table metadata into `CGEN_CPU_DESC`.
- Dependencies: uses `xstormy16-desc.h` and `xstormy16-opc.h` for field/operand enums and `CGEN_FIELDS`; `libiberty` provides `xmalloc`; `xstormy16_cgen_build_insn_regex` is assumed from the descriptor side.
- Integration role: this is the declarative half of xstormy16 support. Assemblers consume syntax/opcode/alias tables for parsing and matching; disassemblers use the same definitions for decode lookup. `xstormy16-ibld.c` depends on the operand identities and field layouts defined here.
- Risks: generated table order and masks matter for ambiguous encodings; alias and real instruction forms share mnemonics heavily, so correctness depends on regex generation and table matching order. Macro entries are heap-allocated during init and expected to persist with the CPU descriptor lifetime.
- Study notes: read `ifmt_*` definitions together with nearby opcode table entries to understand encoding families. The opcode literals often expose the ISA structure more clearly than the enum names.
