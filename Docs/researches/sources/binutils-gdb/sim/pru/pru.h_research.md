# Research: sources/binutils-gdb/sim/pru/pru.h

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/pru/pru.h`
- Purpose: PRU simulator ABI/header defining machine constants, instruction-field convenience macros, simulator state layout, and helper aliases used heavily by `interp.c` and generated ISA code.
- Important symbols/config: IMEM/DMEM defaults (`IMEM_ADDR_DEFAULT`, `DMEM_DEFAULT_SIZE`, `IMEM_DEFAULT_SIZE`); XFR device IDs; register-field macros (`RS1`, `RS2`, `RDSEL`, `BURSTLEN`, `XFR_LENGTH`); signal macros `RAISE_SIGILL`/`RAISE_SIGINT`; MAC register enum; `struct pru_regset`.
- Dependencies/integration: includes `opcode/pru.h` for field extractors and selector enums; `PRU_SIM_CPU(cpu)` ties GNU sim’s `CPU_ARCH_DATA` to `struct pru_regset`; `pru.isa` expansion depends on these macros.
- Risks/study notes: many semantics are encoded as macros rather than functions, so debugging requires expanding macro context; scratchpads are allocated as `[256][32]`, which is simple but memory-heavy; `pc` is stored as 16-bit word address while external interfaces use byte addresses.
