# Research: sources/binutils-gdb/opcodes/xstormy16-opc.h

Source group: `group-000583-df54940b0232`
Grouped report: `Docs/researches/groups/group-000583-df54940b0232_research.md`

## `sources/binutils-gdb/opcodes/xstormy16-opc.h`
- Purpose: generated public opcode header for xstormy16. It exposes instruction IDs, the per-instruction field container, and a few CGEN configuration macros used by assembler/disassembler code.
- Important symbols/configuration: `CGEN_VERBOSE_ASSEMBLER_ERRORS` enables richer assembler diagnostics; `CGEN_DIS_HASH_SIZE 1` and `CGEN_DIS_HASH(buf, value) 0` force all disassembly lookups into one hash bucket; `CGEN_INSN_TYPE` enumerates all instruction kinds and sets `MAX_INSNS`; `struct cgen_fields` stores every decoded/encoded operand and opcode fragment, including split fields like `f_abs24_1`/`f_abs24_2`.
- Dependencies: consumed by both `xstormy16-opc.c` and `xstormy16-ibld.c`, and by CGEN-generated descriptor/runtime code via `CGEN_FIELDS`.
- Integration role: this header is the shared ABI between table-driven opcode metadata and the builder/extractor logic. The field names are the contract referenced by operand switch statements.
- Risks: disassembler hash size of `1` is intentionally pessimistic and may trade performance for simplicity/correctness. The enum includes `XSTORMY16_INSN_SYSCALL`, while the visible opcode table uses a `"--unused--"` placeholder as the tail entry; consumers must rely on generated table consistency rather than human-readable names.
- Study notes: this file is best read as schema, not behavior. The `cgen_fields` layout tells you which operand fragments exist and which ones are composite.
