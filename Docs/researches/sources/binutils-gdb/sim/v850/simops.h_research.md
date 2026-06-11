# Research: sources/binutils-gdb/sim/v850/simops.h

Source group: `group-000667-d6f0eeb90bf2`
Grouped report: `Docs/researches/groups/group-000667-d6f0eeb90bf2_research.md`

## `sources/binutils-gdb/sim/v850/simops.h`
- Purpose: declaration surface for `simops.c` and related V850 semantic helpers.
- Important symbols: flat prototype list of `OP_*` handlers; memory helpers `load_data_mem`/`store_data_mem`; arithmetic/FPU/exception/MPU helpers such as `Add32`, `update_fpsr`, `SignalExceptionFPE`, `v850_div*`, `v850_sh*`, `v850_sat*`.
- Dependencies: includes `sim-fpu.h`, and assumes `SIM_DESC`, `address_word`, and `uint32_t` are already available through surrounding includes.
- Integration role: shared contract between the simulator core and any code that dispatches or reuses semantic helpers; [`v850-sim.h`](sources/binutils-gdb/sim/v850/v850-sim.h) includes it so these APIs become part of the architecture layer.
- Risks: the long manually maintained prototype list can drift from `simops.c`; the header is not self-contained, so include ordering matters.
