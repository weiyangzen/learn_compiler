# Research: sources/binutils-gdb/opcodes/pj-dis.c

Source group: `group-000573-83acca48a07f`
Grouped report: `Docs/researches/groups/group-000573-83acca48a07f_research.md`

## `sources/binutils-gdb/opcodes/pj-dis.c`
Purpose: picoJava bytecode disassembler. It reads opcodes/operands from memory and prints mnemonic plus decoded operands, including variable-length switch instructions.

Important symbols/configuration: `pj_opc_info[512]` supplies opcode metadata; `get_int` reads 32-bit big-endian values; opcode `0xff` is an escape prefix selecting extended entries via `opcode + byte_2`; `tableswitch` and `lookupswitch` handle JVM-style 4-byte alignment and PC-relative branch tables; generic operand decoding uses `ASIZE`, `UNS`, and `PCREL` macros from `opcode/pj.h`.

Dependencies: `disassemble_info` callbacks, `libiberty` array helpers/macros, and the opcode table from `pj-opc.c`.

Integration role: runtime printer for picoJava opcodes in GNU opcodes, with instruction size mostly coming from table metadata except for switch instructions, which compute dynamic length from payload structure.

Risks: `get_int` assembles `*iptr` even if `read_memory_func` reports failure, so it may read uninitialized local bytes before the caller checks `status`. The decoder also special-cases mnemonics by string comparison (`"tableswitch"`, `"lookupswitch"`), making correctness depend on exact table names.

Study notes: this is essentially a JVM-bytecode disassembler with a 0xff extended namespace; most instruction semantics are table-driven, but switches are hard-coded because their layout is data-dependent.
