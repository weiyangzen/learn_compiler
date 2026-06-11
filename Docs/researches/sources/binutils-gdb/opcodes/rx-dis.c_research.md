# Research: sources/binutils-gdb/opcodes/rx-dis.c

Source group: `group-000576-c7ffd278b61e`
Grouped report: `Docs/researches/groups/group-000576-c7ffd278b61e_research.md`

## `sources/binutils-gdb/opcodes/rx-dis.c`
- Purpose: RX disassembler entry point. It bridges `disassemble_info` memory reads to `rx_decode_opcode`, then renders the decoded opcode’s syntax template and operands.
- Important symbols: `RX_Data` tracks current PC and `disassemble_info`; `struct private` holds a `SIGJMP` bailout; `rx_get_byte` is the byte-fetch callback; the `*_names` tables and `get_*` helpers map decoded enum/register values to printable names; `print_insn_rx` is the exported frontend.
- Dependencies: GNU disassembler APIs from `bfd.h`/`dis-asm.h`, RX decode/types from `opcode/rx.h`, translation helpers from `opintl.h`, and `libiberty` for `ARRAY_SIZE`.
- Integration role: `print_insn_rx` is the target-specific hook. It uses the decoder’s `opcode.syntax` mini-format plus `opcode.op[]` metadata to print immediates, registers, memory forms, flags, conditions, and RX-specific bitfield formatting (`%bf` case).
- Risks: decode failure uses `setjmp`/`longjmp`, so cleanup paths are intentionally bypassed; illegal-instruction detection indexes `register_names[opcode.op[i].reg]` directly, so correctness depends on `rx_decode_opcode` not producing out-of-range register numbers; unknown operand types degrade to `[???]` rather than a structured error.
- Study notes: the syntax printer supports modifiers before operand slots (`%S`, `%x`, `%a`), and size suffix emission is operand-type-sensitive for indirect operands only.
