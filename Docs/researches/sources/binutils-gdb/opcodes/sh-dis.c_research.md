# Research: sources/binutils-gdb/opcodes/sh-dis.c

Source group: `group-000577-7802139c5957`
Grouped report: `Docs/researches/groups/group-000577-7802139c5957_research.md`

## `sources/binutils-gdb/opcodes/sh-dis.c`
Purpose: SH disassembler implementation. It matches raw instruction nibbles against `sh_table`, formats operands, and has dedicated handling for SH-DSP double-transfer and parallel-processing instruction forms.

Important symbols/configuration:
- `print_insn_sh`: main entry point. Reads 2 bytes, optionally 4 for SH-2A `arch_op32` instructions, derives `target_arch`, and linearly matches `sh_table`.
- `print_insn_ddt` / `print_insn_ppi`: special decoders for DSP double data transfer and parallel processing instruction fields.
- `print_movxy` and `print_dsp_reg`: operand-format helpers for DSP register/addressing forms.
- `allow_op32`: prevents matching 32-bit encodings when the second halfword cannot be read.
- `relmask`, `disp_pc`, and the post-print literal lookup: used for PC-relative loads to show the referenced constant/symbol.

Dependencies/integration role:
- Depends directly on `sh-opc.h` for `sh_opcode_info`, nibble/arg enums, `sh_table`, and arch-set helpers.
- Uses `disassemble_info` memory and symbol callbacks.
- Bridges BFD machine IDs (`info->mach`) to SH architecture subsets and enforces ISA filtering at disassembly time.

Risks:
- Decode is first-match linear search through a large table; correctness depends on `sh_table` ordering and opcode specificity.
- Many mismatch paths end in `abort()` for supposedly impossible enum states.
- Static cached pointers (`first_movx`, `first_movy`) assume stable `sh_table` layout.
- DSP decoding has architecture-dependent fallback to `.word`; wrong `info->mach` changes meaning substantially.
- PC-relative comment generation temporarily disables `stop_vma`, which is subtle library behavior.

Study notes:
- Read `print_insn_sh` alongside `sh-opc.h`; the nibble matcher is generic and only makes sense with the table.
- The SH-DSP path is separate from normal decode very early (`nibs[0] == 0xf ...`), so study that branch independently.
- The operand printer doubles as semantic documentation for `sh_arg_type`.
