# Research: sources/binutils-gdb/opcodes/pdp11-dis.c

Source group: `group-000573-83acca48a07f`
Grouped report: `Docs/researches/groups/group-000573-83acca48a07f_research.md`

## `sources/binutils-gdb/opcodes/pdp11-dis.c`
Purpose: hand-written PDP-11 disassembler implementation that reads memory, decodes addressing modes, formats operands, and prints one instruction.

Important symbols/configuration: `read_word` reads 16-bit little-endian words; `print_operand` implements PDP-11 addressing modes 0-7, including PC-relative/immediate special cases and jump-marking via `JUMP`; `print_foperand` treats mode 0 as floating register syntax; `print_insn_pdp11` scans `pdp11_opcodes` and dispatches by `PDP11_OPCODE_*` type.

Dependencies: `disassemble_info` callbacks from `disassemble.h`; opcode/type tables from `opcode/pdp11.h`; the concrete opcode table is supplied by `pdp11-opc.c`.

Integration role: this is the runtime decoder/pretty-printer for PDP-11 instructions in GNU opcodes/objdump, with instruction length determined by operand extension words consumed during printing.

Risks: opcode matching is a linear scan over the full table for every instruction; correctness depends on table order and the final catch-all illegal entry. Address calculations use compact shift/sign-extension formulas that are easy to misread when auditing branch behavior.

Study notes: PC-relative addressing is handled inside operand decoding, not as a separate instruction class; some operand formatting decisions depend on mnemonic text comparisons (`"jmp"`, `"jsr"`), which is simple but couples behavior to table names.
