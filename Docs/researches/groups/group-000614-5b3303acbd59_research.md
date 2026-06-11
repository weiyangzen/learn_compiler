## `sources/binutils-gdb/sim/frv/profile-fr550.h`
Purpose: model-specific profiling hook declarations for the FR550 variant of the FRV simulator. This header is a thin dispatch boundary so generic profiling code can call FR550-specific pre/post instruction modeling without depending on implementation details here.

- Important symbols:
  - `fr550_model_insn_before(SIM_CPU *, int)`: per-instruction setup hook, matching the generic profiling pipeline’s “before” phase.
  - `fr550_model_insn_after(SIM_CPU *, int, int)`: per-instruction completion hook, taking `last_p`/group-end style state plus computed cycle count.
- Dependencies:
  - Relies on `SIM_CPU` being defined before inclusion; this is a narrow declaration header rather than a self-contained API surface.
- Integration role:
  - Included by [`profile.c`] to extend machine-independent profiling with FR550-specific behavior selected via `bfd_mach_fr550`.
- Risks:
  - No local include of the type definitions means include order matters.
  - Header only proves the hook contract exists; behavior and invariants must be studied in the corresponding implementation, which is not visible here.
- Study notes:
  - Treat this as part of a polymorphic dispatch family alongside `profile-fr400.h` and `profile-fr500.h`.
  - The `before/after` signature symmetry is important when tracing VLIW group lifecycle through the generic profiler.

## `sources/binutils-gdb/sim/frv/profile.c`
Purpose: machine-independent profiling, latency modeling, cache-request tracking, and VLIW hazard accounting for the FRV simulator, compiled only under `WITH_PROFILE_MODEL_P`. It coordinates register/resource busy state, cache-side completion timing, model-specific hooks, interrupt timing, and profile reporting.

- Important symbols/configuration:
  - Architecture dispatch:
    - `reset_gr_flags`, `reset_fr_flags`, `reset_acc_flags`, `reset_cc_flags` select FR400/450/500 behavior by `STATE_ARCHITECTURE(sd)->mach`.
    - `frvbf_model_insn_before` / `frvbf_model_insn_after` call model-specific `fr400_*`, `fr500_*`, `fr550_*` hooks.
  - Global model state:
    - `model_insn` tracks modeling phase (`FRV_INSN_NO_MODELING`, etc., declared in `profile.h`).
    - `hazard_name[100]` stores the currently most restrictive hazard description used by tracing.
    - `frv_insn_fetch_buffer[]` tracks outstanding instruction-cache fetch requests.
  - Cache request pipeline:
    - `CACHE_QUEUE_ELEMENT` models queued cache operations (`cache_load`, `cache_invalidate`, `cache_flush`, `cache_preload`, `cache_unlock`).
    - `cache_queue` is a fixed-size global queue (`CACHE_QUEUE_SIZE 64`).
    - `request_cache_*` enqueue operations using transient CPU state like `CPU_LOAD_ADDRESS`, `CPU_LOAD_LENGTH`, `CPU_LOAD_SIGNED`, `CPU_LOAD_LOCK`.
    - `activate_cache_requests`, `submit_cache_request`, `request_complete`, `run_caches`, `remove_cache_queue_element`, `copy_load_data` implement delayed submission and completion.
  - Latency/hazard core:
    - `update_latencies`, `update_target_latencies`, `apply_latency_adjustments` manage busy-vs-target latency arrays in `FRV_PROFILE_STATE`.
    - `vliw_wait_for_*`, `load_wait_for_*`, `post_wait_for_*` compute structural/data hazards for registers and execution resources.
    - `update_*_latency`, `increase_*_busy`, `decrease_*_busy`, `update_*_ptime` are the write-side helpers instruction models use.
  - Cycle accounting/reporting:
    - `frv_model_advance_cycles` updates latencies, runs caches, and increments `PROFILE_MODEL_TOTAL_CYCLES`.
    - `handle_resource_wait` applies pending VLIW wait and load-stall adjustment.
    - `trace_vliw_wait_cycles` / `frv_model_trace_wait_cycles` emit hazard wait traces when `TRACE_INSN_P(cpu)`.
    - `frv_profile_info`, `print_parallel`, `print_cache` emit profile summaries when cache/parallel profiling flags are enabled.
- Dependencies:
  - Includes simulator core (`defs.h`, `sim-main.h`), BFD machine identifiers (`bfd.h`), and model headers (`profile.h`, `profile-fr400.h`, `profile-fr500.h`, `profile-fr550.h`).
  - Uses many external simulator macros/functions/types not defined here: `SIM_CPU`, `SIM_DESC`, `CPU_PROFILE_STATE`, `CPU_PROFILE_DATA`, `CPU_VLIW`, `FRV_CACHE`, `frv_cache_*`, `SET_H_GR`, `SET_H_FR`, `frv_interrupt_state`, `frv_queue_external_interrupt`, `sim_io_printf`, `trace_printf`, `INSNS_IN_SLOT`, `MODEL_NAME`.
- Integration role:
  - This is the generic FRV profiling engine instruction semantics likely call into for latency/resource bookkeeping.
  - It sits between decoded instruction execution and lower-level cache/register state, while delegating machine-specific details to FR400/FR500/FR550 hook implementations.
  - It also feeds user-visible profiling output for parallelism and cache behavior.
- Risks:
  - `cache_queue` is global rather than per-CPU; the file itself notes missing SMP support, so concurrent CPUs would conflict.
  - Queue capacity is fixed at 64 and overflows hard via `abort()`.
  - Several correctness-sensitive paths depend on transient CPU-side load metadata being populated and then cleared in the right order.
  - `hazard_name` is a shared static buffer, so concurrent use or nested tracing would be fragile.
  - Large raw loops over `spr_busy[4096]` and related arrays make latency updates simple but potentially costly.
  - Busy counters are intentionally allowed to go negative in some adjustment paths; that is subtle and easy to misuse from model-specific code.
  - The `PROFILE_cache` / `PROFILE_parallel` masks are defined against `PROFILE_INSN_IDX`, which looks suspicious and worth cross-checking against the broader profiling flag scheme.
- Study notes:
  - The key mental model is two-phase latency handling:
    - instruction models accumulate desired target latencies in `*_latency`;
    - end-of-VLIW code promotes them into `*_busy`, advances cycles, then decrements busy state over time.
  - Loads are special: register availability is decoupled from instruction completion and resolved through the cache queue plus optional floating-point post-processing time.
  - `frvbf_model_insn_before`/`after` are the main lifecycle anchors to trace first when studying how a VLIW bundle is modeled.
  - `load_wait_for_FR*` differs from plain `vliw_wait_for_FR*` by actively advancing time until queued loads and post-processing complete.

## `sources/binutils-gdb/sim/frv/profile.h`
Purpose: public profiling API and shared state definition for the FRV simulator. It defines the core `FRV_PROFILE_STATE` data model, hazard/resource helper interfaces, profiling feature flags, and modeling-mode enums consumed by both generic and machine-specific profiling code.

- Important symbols/configuration:
  - `FRV_PROFILE_STATE`:
    - VLIW accounting: `vliw_insns`, `vliw_wait`, `post_wait`, `vliw_cycles`, `past_first_p`, `vliw_branch_taken`, `vliw_load_stall`.
    - Busy arrays: `gr_busy[64]`, `fr_busy[64]`, `acc_busy[64]`, `ccr_busy[8]`, `spr_busy[4096]`, plus `idiv/fdiv/fsqrt/float/media` resource busy arrays and `branch_penalty`.
    - Target latency arrays: `gr_latency`, `fr_latency`, `acc_latency`, `ccr_latency`, `spr_latency`.
    - Adjustment/postprocessing fields: `fr_busy_adjust`, `acc_busy_adjust`, `fr_ptime`.
    - Register-complexity flags: `cur_gr_complex`, `prev_gr_complex`.
    - Branch/fetch/cache auxiliary state: `branch_hint`, `branch_address`, `insn_fetch_address`, `mclracc_*`, `all_cache_entries`.
  - Register helpers:
    - `DUAL_REG`, `DUAL_DOUBLE` compute paired register numbers.
    - `GNER_FOR_GR`, `FNER_FOR_FR` map GR/FR numbers to associated special registers from `opcodes/frv-desc.h`.
  - Profiling API:
    - Latency/resource update functions such as `update_GR_latency`, `update_FR_latency_for_load`, `update_idiv_resource_latency`, `update_branch_penalty`.
    - Hazard/wait functions such as `vliw_wait_for_*`, `load_wait_for_*`, `post_wait_for_*`.
    - Cache request API: `request_cache_load`, `request_cache_flush`, `request_cache_invalidate`, `request_cache_preload`, `request_cache_unlock`.
    - Trace/cycle helpers: `trace_vliw_wait_cycles`, `handle_resource_wait`, `frv_model_advance_cycles`, `frv_model_trace_wait_cycles`.
  - Feature flags/macros:
    - `PROFILE_CACHE_IDX`, `PROFILE_PARALLEL_IDX` extend simulator profile-bit space.
    - `WITH_PROFILE_CACHE_P` and `WITH_PROFILE_PARALLEL_P` test compile-time profiling selection.
    - `FRV_COUNT_CYCLES(cpu, condition)` enables cycle counting when model profiling or interrupt timing is active.
  - Modeling mode:
    - `enum FRV_INSN_MODELING` and external `model_insn` identify pass/writeback stages.
  - Cache-load register typing:
    - `REGTYPE_NONE`, `REGTYPE_FR`, `REGTYPE_ACC`.
- Dependencies:
  - Includes `opcodes/frv-desc.h`, so this API is coupled to opcode/architecture descriptor constants such as `H_SPR_GNER*`, `UNIT_*`, and register numbering conventions.
  - Assumes simulator types/macros like `SIM_CPU`, `INT`, `SI`, `USI`, `DI`, `FRV_CACHE`, and `PROFILE_INFO_CPU_CALLBACK_FN` are available from broader simulator headers.
- Integration role:
  - This header is the contract that model-specific instruction handlers use to record hazards and that `profile.c` implements.
  - It also exposes profile reporting entrypoints and shared state layout, making it central ABI-like glue inside the FRV simulator profiling subsystem.
- Risks:
  - The API surface is large and procedural; callers must sequence updates/waits correctly or profiling accuracy will drift.
  - Very large fixed arrays in `FRV_PROFILE_STATE` make the state object heavy and tightly tied to current architectural limits.
  - The compile-time flag macros for cache/parallel profiling appear to key off `PROFILE_insn` rather than their own bits, which may be intentional reuse or a latent configuration bug.
  - `REGTYPE_ACC` is defined here, but in the visible `profile.c` load queue logic only `REGTYPE_FR` and `REGTYPE_NONE` are materially handled.
- Study notes:
  - Read this file as the glossary for the whole subsystem: it defines every state bucket that `profile.c` mutates.
  - The distinction between `*_busy` and `*_latency` is foundational: busy means currently unavailable; latency means newly produced result delay to be committed at VLIW boundaries.
  - The register-pair macros and GNER/FNER mappings matter when studying paired-register or exception-flag interactions in model-specific code.
