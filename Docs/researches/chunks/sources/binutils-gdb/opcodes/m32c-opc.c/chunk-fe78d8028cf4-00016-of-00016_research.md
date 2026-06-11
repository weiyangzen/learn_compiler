## `sources/binutils-gdb/opcodes/m32c-opc.c`

This chunk is the tail of the generated M32C opcode description for binutils/GDB’s CGEN-based assembler/disassembler. Most of it is a large static opcode table mapping textual syntax plus operand fields to encoding formats (`ifmt_*`) and literal opcode masks/bases. The visible region covers many `add.*` forms, then single-operand/control-flow/system instructions such as `adcf`, `abs`, `brk`, `jmp/jsr`, `ldc`, `push/pop`, `reit/rts`, and string/decimal ops.

Important symbols and configuration visible here:
- `m32c_cgen_insn_opcode_table` tail: entries pair syntax templates like `{ MNEM, OP(G), ... }` with format descriptors and base opcodes.
- `CGEN_IFMT ifmt_add16_bQ_sp`: a custom alias format for macro expansion.
- `m32c_cgen_macro_insn_table` and `m32c_cgen_macro_insn_opcode_table`: currently expose one macro-insn alias, `add.b:q #${Imm-12-s4},sp`.
- Macro helpers `A`, `OPERAND`, `MNEM`, `OP`, `F` are repeatedly defined/undefined to build CGEN tables.
- Hash/config hooks: `asm_hash_insn_p`, `dis_hash_insn_p`, `asm_hash_insn`, `dis_hash_insn`, `set_fields_bitsize`.
- Initialization entrypoint: `m32c_cgen_init_opcode_table(CGEN_CPU_DESC cd)`.

Dependencies and integration role:
- Depends on CGEN core types/macros such as `CGEN_IFMT`, `CGEN_IBASE`, `CGEN_OPCODE`, `CGEN_INSN`, `CGEN_CPU_DESC`, `CGEN_FIELDS`, `CGEN_INSN_ATTR_VALUE`, `CGEN_ASM_HASH_P`, `CGEN_DIS_HASH_P`.
- Uses runtime helpers `xmalloc`, `memset`, and `m32c_cgen_build_insn_regex`.
- `m32c_cgen_init_opcode_table` plugs macro and base opcode entries into the CPU descriptor, builds regexes for assembler matching, installs field sizing, and registers asm/disassembly hash functions/sizes. This is the bridge from static generated tables into the live binutils opcode engine.

Risks and gotchas:
- The file is clearly generator-oriented, and `ifmt_*` names often do not match mnemonic semantics (`add` entries pointing at `ifmt_xor*`, `adcf/abs` using `ifmt_shl*`/`ifmt_rorc*`). In this chunk that looks like shared encoding-layout reuse, but it makes manual auditing error-prone.
- There are multiple duplicate-looking entries (`brk`, `nop`, `reit`, `jmp/jsr` variants, `ldctx/stctx`, `popm/pushm`) with different opcode values; these are likely ISA aliases or alternate encodings, but the table alone does not explain precedence.
- Default hashing is very shallow: assembler hash uses first mnemonic byte modulo 127; disassembler hash uses the first instruction byte. That is simple and fast, but collision-heavy for a dense ISA and pushes more work into later matching.
- `m32c_cgen_init_opcode_table` allocates macro instruction storage with `xmalloc` and stores it in the CPU descriptor; ownership/lifetime is external to this function.

Study notes:
- Treat this file as data-driven ISA metadata, not hand-written semantic code.
- When studying an instruction, read each table row as: comment mnemonic form -> syntax template -> encoding format (`ifmt_*`) -> fixed opcode bits.
- The final initializer functions are the most important non-table logic in this chunk: they show how assembler/disassembler lookup is actually wired.
- For behavior questions, this file answers “how syntax maps to bits” and “how instructions are indexed,” not execution semantics.
