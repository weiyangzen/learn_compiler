# Research: sources/binutils-gdb/sim/m32r/model.c

Source group: `group-000623-92c359e8b2b6`
Grouped report: `Docs/researches/groups/group-000623-92c359e8b2b6_research.md`

## `sources/binutils-gdb/sim/m32r/model.c`

- Purpose: machine-generated CGEN support for the `m32rbf` simulator model. It wires decoded M32R instructions to profiling/timing handlers, CPU initialization hooks, and machine registration data.
- Configuration surface: `WANT_CPU m32rbf`, `WANT_CPU_M32RBF`, `#include "sim-main.h"`, and the large `#if WITH_PROFILE_MODEL_P` block. Profiling support is compiled out entirely when `WITH_PROFILE_MODEL_P` is false; `TIMING_DATA(td)` then collapses to `0`.
- Core symbols: hundreds of `model_m32r_d_*` handlers, parallel `model_test_*` handlers, timing tables `m32r_d_timing[]` and `test_timing[]`, model initializers `m32r_d_model_init` / `test_model_init`, CPU hooks `m32r_init_cpu`, and exported machine descriptor `const SIM_MACH m32r_mach`.
- Handler pattern: each per-insn function pulls decoded operands from `ARGBUF` via a local `FLD(...)` macro, inspects `abuf->written` to derive dependency bitmasks, and calls a unit-specific helper such as `m32rbf_model_m32r_d_u_exec`, `_u_cti`, `_u_cmp`, `_u_load`, `_u_store`, or `_u_mac`. Returned cycle counts are accumulated, sometimes across multiple units for one instruction.
- Timing model: `m32r_d_timing[]` is the real pipeline/profile mapping for the `"m32r/d"` model. It binds instruction enum IDs like `M32RBF_INSN_ADD` to a handler plus unit occupancy/latency tuples; notable visible latencies are `DIV/REM*` at 37 cycles, `MUL` at 4, `_D` loads/stores at 2, and `NOP` at 0.
- Secondary model: `"test"` is a simplified profiling model. Its `model_test_*` handlers mostly ignore operand references and just call `m32rbf_model_test_u_exec`, giving a uniform timing view through `test_timing[]`. This looks intended as a minimal or validation model rather than an architectural one.
- Integration role: `m32r_models[]` exposes the available CPU models to the simulator core. `m32r_init_cpu` binds register accessors, PC accessors, instruction-name lookup, full/fast engine entrypoints, and `CPU_MAX_INSNS = M32RBF_INSN__MAX`. `m32rbf_prepare_run` lazily initializes the instruction-descriptor table with `m32rbf_init_idesc_table`.
- Dependencies visible here: the file depends heavily on types/macros/functions from `sim-main.h` and generated CGEN support, including `SIM_CPU`, `ARGBUF`, `IDESC`, `CGEN_INSN`, `CPU_*` access macros, `zalloc`, `SCACHE`, `m32rbf_fetch_register`, `m32rbf_store_register`, `m32rbf_h_pc_get/set`, and the various `m32rbf_model_*` helpers.
- Risks: this is highly repetitive generated code, so correctness depends on generation templates more than hand review. Visible oddities worth checking against the CGEN spec include placeholder `-1`/`0` operands in many handlers, post-increment store/load handlers that remap fields in non-obvious ways, and special cases like `unlock` that bypass decoded fields. Small generator mistakes here would skew profiler data rather than architectural execution.
- Study notes: read this as metadata glue, not algorithmic logic. The most useful anchors are `m32r_d_timing[]` for cycle behavior, the handler families for operand-dependency encoding, and `m32r_init_cpu`/`m32r_mach` for how the simulator exposes the architecture to the rest of `sim/`.
