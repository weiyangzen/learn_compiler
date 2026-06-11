# Research: sources/binutils-gdb/sim/msp430/msp430-sim.h

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/msp430/msp430-sim.h`
- Purpose: MSP430 per-CPU state definition plus hardware-multiply bookkeeping.
- Important symbols/config: `struct msp430_cpu_state` holds `regs[16]`, CIO hook addresses, 16x16 and 32x32 multiplier configuration/results, and `HWMULT(sd, field)` macro for convenient access.
- Dependencies: generic `CPU_ARCH_DATA` allocation by `sim_open`.
- Integration role: shared state contract used across register accessors, instruction execution, CIO handling, and synthetic MMIO multiplier emulation.
- Risks: integer field types are mixed signed/unsigned and host-width dependent in places (`int regs[16]`), so masking discipline in the `.c` file matters.
- Study notes: the enum pairs `hwmult_type`/`hw32mult_type` are the key to understanding the multiplier register emulation paths in `put_op`/`get_op`.
