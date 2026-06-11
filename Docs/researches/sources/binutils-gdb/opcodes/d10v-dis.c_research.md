# Research: sources/binutils-gdb/opcodes/d10v-dis.c

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/d10v-dis.c`
- Purpose: D10V disassembler entrypoint and operand printer. It reads one 32-bit big-endian word, classifies it by format bits (`FM01/FM10/FM11`), and renders either one long instruction or two packed short instructions.
- Important symbols: `PC_MASK` preserves the D10V segmented 18-bit PC shape; `print_operand` handles register/immediate/address formatting and D10V-specific tokens like `@`, `@(`, `@-`, `+`, `-`; `dis_long`, `dis_2_short`, and `print_insn_d10v` are the main decode stages.
- Dependencies: Relies on `opcode/d10v.h` for `d10v_opcode`, `d10v_operand`, format/flag constants, opcode/operand tables, and predefined register metadata exported from `d10v-opc.c`. Uses `disassemble_info` callbacks for memory reads, address printing, and output.
- Integration role: This is the runtime consumer of the static D10V opcode/operand tables. `disassemble.c` selects `print_insn_d10v` for `bfd_arch_d10v`.
- Risks: Opcode matching is linear over `d10v_opcodes`; ambiguous table ordering matters. Address sign handling is manual and sensitive to operand bit widths. `need_paren` is a simple delayed close-paren flag, so formatting correctness depends on operand-table conventions.
- Study notes: Long-format register operands shift by an extra 15 bits in `LONG_L`. PC-relative address printing changes behavior when `INSN_HAS_RELOC` is set, bypassing `memaddr` adjustment.
