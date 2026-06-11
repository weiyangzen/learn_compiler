# Research: sources/binutils-gdb/opcodes/tic30-dis.c

Source group: `group-000578-0b34af8fcf74`
Grouped report: `Docs/researches/groups/group-000578-0b34af8fcf74_research.md`

## `sources/binutils-gdb/opcodes/tic30-dis.c`
- Purpose: disassembler for TMS320C30 instructions, including normal, parallel, and branch forms.
- Important symbols/configuration: instruction-class macros (`GET_TYPE`, `TWO_OPERAND_*`, `PAR_STORE`, `BRANCHES`); state types `struct instruction`; lookup routine `get_tic30_instruction`; operand printers `get_register_operand`, `get_indirect_operand`; TMS-float converter `cnvt_tmsfloat_ieee`; renderers `print_two_operand`, `print_three_operand`, `print_par_insn`, `print_branch`; entrypoint `print_insn_tic30`; global `_pc`.
- Dependencies: `opcode/tic30.h` for instruction/register/addressing tables (`tic30_optab`, `tic30_paroptab`, `tic30_regtab`, `tic30_indaddr_tab`) and operand metadata; `disassemble.h`; libc/math.
- Integration role: decodes a 32-bit instruction directly from `info->buffer`, finds the template by masked comparisons, and formats architecture-specific addressing modes, parallel issue syntax, branch targets, and immediate floats.
- Risks: many fixed-size local buffers and manual string assembly; `_pc` is global mutable state; float conversion depends on host floating-point behavior; branch symbol annotation only uses the first symbol in `info->symbols`; template scans are linear.
- Study notes: the design is table-driven but with substantial per-architecture formatting logic. The indirect-address printer is the most architecture-specific part, especially the mode/displacement synthesis.
