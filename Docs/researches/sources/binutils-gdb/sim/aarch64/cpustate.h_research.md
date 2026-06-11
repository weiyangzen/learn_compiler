# Research: sources/binutils-gdb/sim/aarch64/cpustate.h

Source group: `group-000593-3054b2c1a8f8`
Grouped report: `Docs/researches/groups/group-000593-3054b2c1a8f8_research.md`

## `sources/binutils-gdb/sim/aarch64/cpustate.h`
Purpose: declares the public architectural state API and defines the core register/value types used across the simulator.

Important symbols/configuration:
- `GReg` enumerates `R0..R31` with aliases `FP=R29`, `LR=R30`, `SP=R31`, `ZR=R31`.
- `VReg` enumerates `V0..V31`.
- `GRegister` union overlays signed/unsigned 8/16/32/64-bit views, with host-endianness-specific layout for big-endian hosts.
- `FRegister` union overlays scalar float/double plus raw/vector integer and floating lane arrays for 128-bit SIMD state.
- `FlagIdx` / `FlagMask` define CPSR bits in `V,C,Z,N` order; `CPSR_ALL_FLAGS` limits simulator handling to those flags.
- `FPSRIdx` / `FPSRMask` define modeled exception bits; `FPSR_ALL_FPSRS` is the allowed mask.
- Declares all GPR, FP, vector, PC, CPSR/FPSR, thread-id, and FPCR accessors.
- `aarch64_get_instr(cpu)` is a macro directly reading `AARCH64_SIM_CPU(cpu)->instr`.

Dependencies:
- Pulls `sim/sim.h` and `sim-main.h` for `sim_cpu` and simulator core types.
- The instruction accessor macro depends on `AARCH64_SIM_CPU` from `aarch64-sim.h`, but that header is not included here; inclusion order matters in users.

Integration role:
- Shared contract between execution logic, memory/system helpers, and GDB interface code.

Risks:
- The comment “Some instructions mix these access modes (e.g. `ADD X0, X1, W2`)" is conceptual; the API itself relies on callers choosing the correct accessor, so misuse is easy.
- The header exposes only a subset of system state; not all architectural registers are modeled here.
- Inclusion coupling around `aarch64_get_instr` can create fragile compile dependencies.

Study notes:
- This file is the authoritative map for register naming, aliasing, and typed register views.
- The unions show the simulator is storing raw bits and reinterpreting them, rather than modeling separate physical subregisters.
