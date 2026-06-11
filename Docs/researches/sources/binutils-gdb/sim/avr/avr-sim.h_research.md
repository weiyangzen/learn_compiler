# Research: sources/binutils-gdb/sim/avr/avr-sim.h

Source group: `group-000594-e73382b89608`
Grouped report: `Docs/researches/groups/group-000594-e73382b89608_research.md`

## `sources/binutils-gdb/sim/avr/avr-sim.h`
Purpose: AVR simulator architecture-private state definitions.

Important symbols/configuration:
- `struct avr_sim_cpu` stores only:
  - `pc`: program counter
  - `cycles`: cycle counter
- `struct avr_sim_state` stores:
  - `avr_pc22`: whether the AVR variant uses a PC wider than 16 bits.
- Access macros:
  - `AVR_SIM_CPU(cpu)` casts `CPU_ARCH_DATA(cpu)`
  - `AVR_SIM_STATE(sd)` casts `STATE_ARCH_DATA(sd)`

Dependencies:
- `<stdint.h>`
- Implicit dependence on simulator core storage hooks `CPU_ARCH_DATA` and `STATE_ARCH_DATA`.

Integration role:
- Defines the per-CPU and per-simulator “extra” payloads allocated by the generic sim framework and filled in by the AVR backend.

Risks:
- This struct intentionally models only a tiny amount of CPU state; other architectural state must live elsewhere. In this subset, that state is kept in file-static memory in `interp.c`, so the header alone does not describe the full machine state.
- `pc` is `uint32_t`; that sets an upper bound on represented instruction addresses in this backend.

Study notes:
- This file is the type anchor for AVR-specific callbacks in `interp.c`.
- The split between `avr_sim_cpu` and `avr_sim_state` is important: execution state vs target-variant configuration.
