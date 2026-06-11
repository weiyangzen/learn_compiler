# Research: sources/binutils-gdb/sim/m32r/model2.c

Source group: `group-000623-92c359e8b2b6`
Grouped report: `Docs/researches/groups/group-000623-92c359e8b2b6_research.md`

## `sources/binutils-gdb/sim/m32r/model2.c`

- Purpose: machine-generated CGEN simulator-model support for `m32r2f`, the M32R2 variant. Like `model.c`, it connects decoded instructions to profiling handlers, timing tables, CPU setup, and machine registration.
- Configuration surface: `WANT_CPU m32r2f`, `WANT_CPU_M32R2F`, inclusion of `sim-main.h`, and a single `#if WITH_PROFILE_MODEL_P` region. Unlike `model.c`, this file defines only one exposed model, `"m32r2"`.
- Core symbols: per-instruction handlers `model_m32r2_*`, timing table `m32r2_timing[]`, model initializer `m32r2_model_init`, CPU setup `m32r2_init_cpu`, run preparation `m32r2f_prepare_run`, and exported machine descriptor `const SIM_MACH m32r2_mach`.
- Handler pattern: same structure as `model.c`. Each handler extracts operands from a decoded `ARGBUF`, derives a `referenced` bitmask from operand presence and `abuf->written`, and dispatches to unit helpers such as `m32r2f_model_m32r2_u_exec`, `_u_cti`, `_u_cmp`, `_u_load`, `_u_store`, and `_u_mac`.
- Architectural coverage visible here is broader than M32R/D: beyond the shared arithmetic/branch/load/store set, M32R2 adds instructions like `BCL*`/`BNCL*`, `JC`/`JNC`, `CMPEQ`, `CMPZ`, byte/halfword divide and remainder variants (`DIVH`, `DIVB`, `DIVUH`, `DIVUB`, `REMH`, `REMB`, etc.), saturating ops (`SATB`, `SATH`, `SAT`), packed compare `PCMPBZ`, several `*_A` MAC/MUL forms, `SADD`, `SC`, and `SNC`.
- Timing model: `m32r2_timing[]` is the important profiling table. It maps `M32R2F_INSN_*` enums to handlers plus unit/latency tuples. Visible latencies mirror M32R/D for many common ops, but add differentiated timings for short-width divide/remainder variants at 21 cycles, full-width divide/remainder at 37, `MUL` at 4, and `_D` memory ops at 2.
- Integration role: `m32r2_models[]` registers the `"m32r2"` model; `m32r2_init_cpu` installs register/PC accessors, instruction-data lookup, engine entrypoints, and `CPU_MAX_INSNS = M32R2F_INSN__MAX`. `m32r2f_prepare_run` lazily initializes instruction descriptors through `m32r2f_init_idesc_table`.
- Dependencies visible here: same simulator/CGEN infrastructure class as `model.c`, but using the M32R2-specific symbol family: `m32r2f_fetch_register`, `m32r2f_store_register`, `m32r2f_h_pc_get/set`, `m32r2f_engine_run_full/fast`, `m32r2f_model_*` helper units, and `M32R2F_INSN_*` enums.
- Risks: again, the main risk is generator/template correctness. The file contains many near-identical handlers with subtle operand-field differences, so wrong field selection or dependency-bit assignment would produce misleading performance profiles. The visible mixed use of direct references, conditional `insn_referenced` masking, and non-obvious field remapping in post-increment handlers makes this especially sensitive to instruction-format definitions.
- Study notes: focus on `m32r2_timing[]` to understand the exposed pipeline/performance model and on the added M32R2-only instruction families to see what changed versus `m32r`. The bottom-of-file CPU and machine descriptors show the simulator integration boundary; the handler bodies mostly encode operand plumbing for profiler bookkeeping rather than instruction semantics.
