# Research: sources/binutils-gdb/sim/frv/profile.h

Source group: `group-000614-5b3303acbd59`
Grouped report: `Docs/researches/groups/group-000614-5b3303acbd59_research.md`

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
