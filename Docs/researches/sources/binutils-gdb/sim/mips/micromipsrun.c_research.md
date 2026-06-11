# Research: sources/binutils-gdb/sim/mips/micromipsrun.c

Source group: `group-000629-fb4d28630d47`
Grouped report: `Docs/researches/groups/group-000629-fb4d28630d47_research.md`

## `sources/binutils-gdb/sim/mips/micromipsrun.c`
Run loop for microMIPS-capable simulation, including switching between MIPS32 and microMIPS execution.

Important symbols/configuration:
- `micromips_instruction_decode` chooses 16-bit vs 32-bit microMIPS decode based on instruction form or forced delay-slot size
- `sim_engine_run` tracks `state->isa_mode` and switches back to microMIPS when PC low bit indicates it
- Uses three generated decoders: `micromips16_idecode_issue`, `micromips32_idecode_issue`, `micromips_m32_idecode_issue`

Dependencies/integration:
- Depends on `struct mips_sim_state::isa_mode` from `sim-main.h`
- Uses generated microMIPS headers plus normal `IMEM32` for MIPS32 mode
- Shares event loop structure with `m16run.c`

Risks:
- Mixed-mode control depends on both `isa_mode` state and tagged addresses
- Invalid forced 16-bit delay-slot decode aborts immediately
- Comments note this file duplicates only a subset of generated support macros to avoid config mismatches

Study notes:
- Useful file for understanding how the simulator models ISA mode transitions without separate CPU objects
- `MICROMIPS_MINOR_OPCODE` is the visible heuristic for choosing 16-bit vs 32-bit microMIPS decode
