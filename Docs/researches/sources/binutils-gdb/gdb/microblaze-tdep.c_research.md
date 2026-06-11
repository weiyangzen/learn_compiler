# Research: sources/binutils-gdb/gdb/microblaze-tdep.c

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/microblaze-tdep.c`
- Purpose: primary target-dependent GDB architecture implementation for Xilinx MicroBlaze: register definitions, prologue analysis, frame unwinding, return-value ABI, single-step next-PC logic, DWARF register mapping, and gdbarch initialization.
- Important symbols/config: instruction-shape macros (`IS_UPDATE_SP`, `IS_SPILL_REG`, etc.), `microblaze_analyze_prologue`, `microblaze_skip_prologue`, `microblaze_frame_cache`/`microblaze_frame_unwind`, `microblaze_return_value`, `microblaze_get_next_pcs`, `dwarf2_to_reg_map`, and `microblaze_gdbarch_init`.
- Dependencies: disassembler/opcodes support, frame/unwind infrastructure, target descriptions from generated feature files, remote protocol g-packet guessing, and OSABI extension hooks.
- Integration role: this is the architecture backbone for MicroBlaze in GDB; it wires register names/types, breakpoints, stepping, unwinders, frame base logic, and return-value conventions into `gdbarch`.
- Risks: prologue analysis is heuristic and explicitly sensitive to compiler-generated instruction sequences; `microblaze_get_next_pcs` handles delay slots and `imm` prefix state manually, so branch-stepping bugs are plausible if instruction decoding evolves.
- Study notes: start with `microblaze_gdbarch_init`, then read `microblaze_analyze_prologue` and `microblaze_get_next_pcs`; those contain most architecture-specific reasoning.
