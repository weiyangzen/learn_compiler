# Research: sources/binutils-gdb/opcodes/cgen-asm.c

Source group: `group-000538-052df0a6de6c`
Grouped report: `Docs/researches/groups/group-000538-052df0a6de6c_research.md`

## `sources/binutils-gdb/opcodes/cgen-asm.c`
- Purpose: generic CGEN assembler-side support shared by generated target assemblers, mainly hash-table construction and primitive operand parsing/validation helpers.
- Important symbols: `cgen_set_parse_operand_fn`/`cgen_init_parse_operand` manage the target callback; `build_asm_hash_table` populates mnemonic hash chains from compiled-in and runtime-added instructions; `cgen_asm_lookup_insn` queries that table; `cgen_parse_keyword`, `cgen_parse_signed_integer`, `cgen_parse_unsigned_integer`, `cgen_parse_address` provide reusable parsing shims; `cgen_validate_*` report range errors.
- Configuration model: instruction lookup is driven by target-supplied `asm_hash_p`/`asm_hash`; runtime-added instructions and macro-insns are appended after built-ins, with later additions preferred.
- Dependencies: uses `opcode/cgen.h` types/tables/callbacks, BFD reloc/result types, `safe-ctype`, and `libiberty` allocation.
- Integration role: sits below generated `cgen-asm.in` output; target assemblers use this file for mnemonic indexing and default operand parsing paths while supplying architecture-specific parse callbacks.
- Risks: several helpers return pointers to static buffers for diagnostics; hash tables are lazily built and stored in `CGEN_CPU_DESC`, so lifetime and reuse are descriptor-scoped; signed-integer parsing includes a special 64-bit host sign-extension fix that is subtle but necessary.
- Study notes: this file is infrastructure, not syntax-specific logic; the most important contract is the callback shape of `parse_operand_fn`, which all target-generated assemblers rely on.
