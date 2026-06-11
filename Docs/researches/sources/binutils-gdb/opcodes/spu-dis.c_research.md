# Research: sources/binutils-gdb/opcodes/spu-dis.c

Source group: `group-000578-0b34af8fcf74`
Grouped report: `Docs/researches/groups/group-000578-0b34af8fcf74_research.md`

## `sources/binutils-gdb/opcodes/spu-dis.c`
- Purpose: SPU disassembler entrypoint implementing `print_insn_spu` for objdump/GDB-style consumers.
- Important symbols/configuration: static `spu_disassemble_table[1<<11]`; lazy initializer `init_spu_disassemble`; opcode classifier `get_index_for_opcode`; main printer `print_insn_spu`. Argument decoding is driven by `op_index->arg[]` and `DECODE_INSN_*` macros from `opcode/spu.h`.
- Dependencies: `disassemble.h` for `disassemble_info`, `opcode/spu.h` for `struct spu_opcode`, operand tags (`A_T`, `A_S18`, etc.), insn-type enums (`RRR`, `RI18`, `LBT`, ...), decode macros, and mnemonic tags (`M_BI`, `M_SYNC`, ...). Reads the opcode table from externs `spu_opcodes[]` and `spu_num_opcodes`.
- Integration role: builds a fast top-level decode table keyed by the high 11 bits, then refines matching based on instruction format width. Unknown instructions fall back to `.long 0x...`; known instructions are rendered with mnemonic, optional branch/sync suffix bits, operands, and a hex comment for larger immediates.
- Risks: lazy static initialization is not synchronized; `init_spu_disassemble` assumes opcode 0 is always populated and uses slot 0 as the init sentinel; decode precedence depends on the exact mask order in `get_index_for_opcode`; formatting behavior mixes numeric and symbolic address output based on callback availability.
- Study notes: the key idea is “decode by progressively narrower opcode masks according to insn type”. The branch-like suffix logic is separate from the opcode table and is keyed by enum position (`tag = op_index - spu_opcodes`), so table order matters indirectly.
