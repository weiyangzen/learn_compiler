# Research: sources/binutils-gdb/opcodes/mt-opc.h

Source group: `group-000569-9c68bb00af3b`
Grouped report: `Docs/researches/groups/group-000569-9c68bb00af3b_research.md`

## `sources/binutils-gdb/opcodes/mt-opc.h`
- Purpose: generated opcode header defining MT instruction enums, hash-policy macros, and the `struct cgen_fields` layout shared by encode/decode/print paths.
- Important configuration: `CGEN_VALIDATE_INSN_SUPPORTED`, `CGEN_VERBOSE_ASSEMBLER_ERRORS`, custom `CGEN_DIS_HASH_SIZE 8` with `CGEN_DIS_HASH(buf, value) (((*(unsigned char *)(buf)) >> 5) % 8)`, and assembler hash override `CGEN_ASM_HASH(insn) mt_asm_hash(insn)`.
- Key ABI-like contract: `enum cgen_insn_type` fixes instruction IDs from `MT_INSN_INVALID` through `MT_INSN_DFBR`, and `MAX_INSNS` depends on the last enum. `struct cgen_fields` enumerates every raw field slot (`f_sr1`, `f_imm16s`, `f_loopo`, `f_cb1incr`, etc.) used across generated code.
- Integration role: included by `mt-desc.c`, `mt-dis.c`, `mt-ibld.c`, and `mt-opc.c`; it is the common schema for operand extraction/insertion and instruction indexing. The empty `CGEN_INIT_*` macros are target hooks left unused for MT.
- Dependencies: requires a prior `CGEN_CPU_DESC`/`CGEN_INSN` context from `mt-desc.h` and generic CGEN types from transitive includes.
- Risks/study notes: `struct cgen_fields` layout is effectively a generated ABI inside libopcodes for this target. Any manual edits would desynchronize switch statements and format tables immediately; because files are generated, debugging usually means tracing generator inputs rather than patching this header.
