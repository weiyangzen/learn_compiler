# Research: sources/binutils-gdb/opcodes/m32r-opc.h

Source group: `group-000560-d86ebf2ba4b3`
Grouped report: `Docs/researches/groups/group-000560-d86ebf2ba4b3_research.md`

## `sources/binutils-gdb/opcodes/m32r-opc.h`
Purpose: generated opcode-side header for M32R. It publishes the instruction enum, disassembly hash override, and `struct cgen_fields`.

Important symbols/configuration: `CGEN_DIS_HASH` is redirected to `m32r_cgen_dis_hash`, `CGEN_INSN_TYPE` enumerates every real instruction, `MAX_INSNS` sizes opcode/opinst tables, and `struct cgen_fields` holds all parsed/extracted operand state.

Dependencies: used by asm/dis/ibld/opinst code, with the hash function implemented in `m32r-opc.c`.

Integration role: this is the shared field-layout contract. Every generated switch in the target reads or writes members like `f_r1`, `f_simm16`, `f_disp24`, and `f_accd`.

Risks: all fields are stored as `long`, so sign/width discipline is pushed into surrounding code. The empty `CGEN_INIT_PARSE/INSERT/EXTRACT/PRINT` hooks mean there is no target-local initialization here; consumers must rely on the other init functions.

Study notes: `struct cgen_fields` is logical, not physical. Several logical operands reuse the same storage members (`dr`/`src1` use `f_r1`, `sr`/`src2` use `f_r2`), which explains some repetition in builder/printer switches.
