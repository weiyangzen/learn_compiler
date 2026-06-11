# Research: sources/binutils-gdb/sim/frv/profile.c

Source group: `group-000614-5b3303acbd59`
Grouped report: `Docs/researches/groups/group-000614-5b3303acbd59_research.md`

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
