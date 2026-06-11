# Research: sources/binutils-gdb/opcodes/pj-opc.c

Source group: `group-000573-83acca48a07f`
Grouped report: `Docs/researches/groups/group-000573-83acca48a07f_research.md`

## `sources/binutils-gdb/opcodes/pj-opc.c`
Purpose: static picoJava opcode metadata table covering base and `0xff`-extended opcodes.

Important symbols/configuration: `pj_opc_info[512]` entries encode opcode byte, optional secondary byte, instruction length, two operand descriptors, and mnemonic. Operand descriptor kinds visible here include signed/unsigned immediates and PC-relative offsets (`O_8`, `O_16`, `O_U8`, `O_U16`, `O_R16`, `O_R32`, `O_N`).

Dependencies: `opcode/pj.h` defines `pj_opc_info_t` and operand encoding macros used by `pj-dis.c`.

Integration role: the disassembler indexes directly by primary opcode, or by `0xff + second_byte` for extended instructions. Length and operand metadata drive generic operand decoding, while a few names trigger specialized switch decoding.

Risks: correctness is highly table-dependent; typoed mnemonics are user-visible and may affect special-case handling. There is at least one visible mnemonic typo, `invokevirtiual_quick_w`, which would print as-is. Numerous `"bad_*"` placeholders indicate reserved/invalid space rather than implemented decoding.

Study notes: the table mixes standard JVM bytecodes with picoJava-specific quick/privileged/cache operations. Extended opcodes are densely enumerated, but many slots intentionally remain `"bad"`.
