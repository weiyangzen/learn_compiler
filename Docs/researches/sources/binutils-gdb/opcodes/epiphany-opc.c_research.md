# Research: sources/binutils-gdb/opcodes/epiphany-opc.c

Source group: `group-000543-6e147c4b7c47`
Grouped report: `Docs/researches/groups/group-000543-6e147c4b7c47_research.md`

## `sources/binutils-gdb/opcodes/epiphany-opc.c`
- Purpose: machine-generated opcode metadata for Epiphany. It defines instruction formats, the main opcode table, alias/macro tables, and the hash/init hooks used by assembler and disassembler setup.
- Important symbols: `ifmt_*` `CGEN_IFMT` structs describe bit layouts and masks; `epiphany_cgen_insn_opcode_table` is the primary instruction table; `epiphany_cgen_macro_insn_table` plus `epiphany_cgen_macro_insn_opcode_table` describe aliases/relaxable forms; `asm_hash_insn[_p]` and `dis_hash_insn[_p]` choose lookup buckets; `epiphany_cgen_init_opcode_table` allocates macro `CGEN_INSN` entries, attaches opcode pointers, builds regexes, and publishes hash settings.
- Configuration and encoding notes: the file models both 16-bit and 32-bit forms extensively, especially for branches, loads/stores, conditional moves, special-register moves, and floating-point operations. Alias entries carry attributes like `RELAXABLE`, `RELAXED`, `ALIAS`, `NO_DIS`, `COND_CTI`, and `UNCOND_CTI`.
- Dependencies: Epiphany descriptors/operand enums, CGEN runtime, `libiberty` for `xmalloc`, and `epiphany_cgen_build_insn_regex` supplied elsewhere. Hash behavior also depends on macros that can be overridden, including the override in `epiphany-opc.h`.
- Integration role: this is the canonical instruction catalog. Parsers and printers consume the syntax strings; encoders/decoders use the associated `ifmt_*` field descriptions and opcode base values.
- Risks: multiple opcode entries share the same mnemonic with different operand widths/forms, so correct lookup depends heavily on syntax parsing and hashing; macro tables are heap-backed at init time and must stay aligned with opcode tables; `NO_DIS` aliases are intentionally hidden from disassembly hash population, which can surprise readers tracing only mnemonic names.
- Study notes: separate “real” instructions from alias syntax. The base opcode table represents encodings; the macro tables represent user-facing spellings and relaxation variants. For any mnemonic, check whether you are looking at a concrete encoding or only an alias wrapper.
