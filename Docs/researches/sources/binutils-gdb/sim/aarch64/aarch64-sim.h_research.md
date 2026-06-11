# Research: sources/binutils-gdb/sim/aarch64/aarch64-sim.h

Source group: `group-000593-3054b2c1a8f8`
Grouped report: `Docs/researches/groups/group-000593-3054b2c1a8f8_research.md`

## `sources/binutils-gdb/sim/aarch64/aarch64-sim.h`
Purpose: defines the per-core private simulator state for AArch64 and the simulator-visible register numbering used by the GDB/sim bridge.

Important symbols/configuration:
- `struct aarch64_sim_cpu` stores integer regs `gr[33]`, FP/vector regs `fr[32]`, `pc`, `CPSR`, `FPSR`, `FPCR`, `nextpc`, decoded `instr`, and thread pointer `tpidr`.
- `gr[32]` is a deliberate extra slot used as a hardwired zero register backing store.
- `AARCH64_SIM_CPU(cpu)` casts `CPU_ARCH_DATA(cpu)` to the architecture-private state.
- `aarch64_regno` maps simulator/GDB register numbers: GPRs `0..31`, FP regs `32..63`, then `PC`, `CPSR`, `FPSR`.

Dependencies:
- Uses `GRegister`/`FRegister` from `cpustate.h`.
- Relies on `CPU_ARCH_DATA` from the shared sim framework.

Integration role:
- Central data contract between register/state helpers (`cpustate.c`), memory/execution code, and the GDB-facing interpreter (`interp.c`).

Risks:
- The exposed register numbering only includes `FPSR`, not `FPCR` or `tpidr`, so external register access is intentionally incomplete.
- Zero-register behavior depends on higher-level helpers respecting the extra `gr[32]` convention.

Study notes:
- Read this first; it explains why later helpers special-case `R31` and why `aarch64_update_PC` rezeros `gr[32]`.
