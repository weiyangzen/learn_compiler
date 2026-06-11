# Research: sources/binutils-gdb/opcodes/cris-desc.h

Source group: `group-000540-33465129ca22`
Grouped report: `Docs/researches/groups/group-000540-33465129ca22_research.md`

## `sources/binutils-gdb/opcodes/cris-desc.h`
- Purpose: Generated public header for the CRIS CGEN description. It exposes enum spaces, size limits, attribute accessors, hardware/operand/ifield ids, and extern declarations needed by generic CGEN code and `cris-desc.c`.
- Important symbols: machine/ISA enums (`MACH_*`, `ISA_*`), ifield/hardware/operand attribute enums, generated type ids like `IFIELD_TYPE`, `CGEN_HW_TYPE`, `CGEN_OPERAND_TYPE`, and constants such as `CGEN_MIN_INSN_SIZE`, `CGEN_MAX_INSN_SIZE`, `MAX_OPERANDS`, and `MAX_HW`.
- Dependencies: includes `opcode/cgen.h` after defining CRIS-specific enums/macros, and matches the data emitted in `cris-desc.c`.
- Integration role: this is the compile-time ABI for the generated CRIS descriptor. Other code uses these enums/macros to index tables and interpret attribute bitsets consistently.
- Risks: generated header, so enum order and constants must stay synchronized with the generated `.c` files. There are repeated `extern` declarations for some keyword tables (for example `cris_cgen_opval_gr_names_pcreg` and `cris_cgen_opval_p_names_v10`), which is harmless but indicates generator duplication/noise.
- Study notes: this header is distinct from handwritten `opcode/cris.h`. It describes the CGEN model of the ISA, not the hand-authored opcode matcher used by `cris-dis.c`/`cris-opc.c`.
