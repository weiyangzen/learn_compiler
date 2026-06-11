## `sources/binutils-gdb/sim/frv/options.c`
- Purpose: registers FRV simulator CLI options and applies them to simulator state, mainly profiling, cache geometry, timer interrupt injection, and memory latency.
- Important symbols/config: `frv_options[]` exposes `--data-cache`, `--insn-cache`, `--profile-cache`, `--profile-parallel`, `--timer`, `--memory-latency`, plus `-p/--profile`. `OPTION_START`-relative enum values identify FRV-only switches.
- Core helpers: `parse_size` wraps `strtoul`; `check_pow2` validates cache dimensions; `parse_cache_option` parses `WAYS[,SETS[,LINESIZE]]` and pushes settings into each `FRV_CACHE`, then calls `frv_cache_init`.
- Dependencies/integration: tightly coupled to simulator-wide macros/types from `sim-main.h` and `sim-options.h` such as `SIM_DESC`, `STATE_CPU`, `CPU_DATA_CACHE`, `CPU_INSN_CACHE`, `WITH_PROFILE_*`, `set_profile_option_mask`, `sim_profile_set_option`, and global `frv_interrupt_state`.
- Risks: parsing is permissive and mostly ignores trailing junk; `check_pow2` treats `0` as acceptable, so zero works as an implicit “use default” sentinel only if downstream `frv_cache_init` honors that convention; option handling mutates global/per-CPU state directly with little validation beyond timer interrupt range.
- Study notes: this is the control-plane entry for FRV simulation knobs; follow `frv_cache_init`, `frv_interrupt_state`, and profile option helpers to see how command-line flags alter timing/profiling behavior.

## `sources/binutils-gdb/sim/frv/pipeline.c`
- Purpose: per-instruction VLIW setup hook that normalizes processor status before an instruction enters its assigned FRV slot.
- Important symbols: global `insns_in_slot[UNIT_NUM_UNITS]` tracks slot usage; `frv_vliw_setup_insn` clears `frv_interrupt_state.ne_index`, inspects the pending slot via `CPU_VLIW(current_cpu)`, and updates FSR/MSR side effects based on instruction class.
- Behavior: first floating-point instruction in a VLIW clears `FSR0.FTT`; media instructions clear `MSR0` or `MSR1` overflow/SIE bits unless `CGEN_INSN_PRESERVE_OVF` is set; `COUNT_INSNS_IN_SLOT` records slot occupancy.
- Dependencies/integration: relies on classification helpers/macros from the FRV simulator core (`frv_is_float_insn`, `frv_is_media_insn`, `frv_is_float_major`, `GET_FSR`, `SET_FSR_FTT`, `GET_MSR`, `SET_MSR`, unit IDs like `UNIT_FM0`).
- Risks: correctness depends on `vliw->next_slot - 1` always being valid and `current_vliw` already populated; side effects are heavily macro-driven and implicit, so slot numbering mismatches would be hard to diagnose.
- Study notes: this file is short but central for architectural status-bit hygiene across bundled VLIW issue groups; pair it with instruction decode metadata and VLIW scheduling structures in `sim-main.h`.

## `sources/binutils-gdb/sim/frv/profile-fr400.c`
- Purpose: FR400-specific timing/profiling model for FRV simulator execution units, enabled only under `WITH_PROFILE_MODEL_P`.
- Important symbols/config: `fr400_model_insn_before/after` snapshot per-VLIW state; many static bitset helpers track prior uses of FRs/ACCs (`cur_fp_load`, `cur_fr_p4`, `cur_fr_p6`, `cur_acc_p2`, `cur_acc_p4`) inside `MODEL_FR400_DATA`; exported unit handlers are named `frvbf_model_fr400_u_*`.
- Core modeling pattern: pass 1 (`FRV_INSN_MODEL_PASS_1`) computes stalls by waiting on registers/resources and sometimes reducing busy counts when special reuse rules apply; pass 2 writes latencies/ptimes/resource occupancy (`update_*_latency`, `update_*_ptime`, `update_*_resource_latency`).
- Dependencies/integration: built on `SIM_CPU`, `IDESC`, `FRV_PROFILE_STATE`, `CPU_MODEL_DATA`, `CPU_PROFILE_STATE`, VLIW slot lookup via `CPU_VLIW`, plus a large set of simulator helpers for GR/FR/ACC/CCR/resource waits. Many handlers delegate to `frvbf_model_fr500_u_*`, so FR400 is implemented partly as deltas over FR500 behavior.
- Notable behavior: custom branch penalty model (`frvbf_model_fr400_u_branch`) adds taken/prediction/alignment penalties; media handlers distinguish several micro-pipelines (`p2`, `p4`, `p6`) and special-case quad/dual register groupings with `DUAL_REG`.
- Risks: the file is dense and repetition-heavy, so copy/paste divergence is easy; correctness depends on delicate busy-count adjustments being restored symmetrically; many rules encode table-driven hardware behavior in handwritten control flow, making regression review difficult.
- Study notes: useful anchor points are `fr400_model_insn_before/after`, `frvbf_model_fr400_u_idiv`, `frvbf_model_fr400_u_fr_load`, and the media-unit family, which show the overall latency-accounting style reused throughout the file.

## `sources/binutils-gdb/sim/frv/profile-fr400.h`
- Purpose: minimal public interface for the FR400 profiling model.
- Important symbols: declares `fr400_model_insn_before`, `fr400_model_insn_after`, and reset helpers for GR/FR/ACC flags.
- Dependencies/integration: included by FR400 and FR450 model code; assumes `SIM_CPU` and `INT` are already visible from surrounding simulator headers.
- Risks: no include of `sim-main.h` here, so it is intentionally lightweight but dependent on include order.
- Study notes: this header exposes only lifecycle/reset entry points; the actual per-unit model surface appears to be provided implicitly elsewhere via generated/central declarations.

## `sources/binutils-gdb/sim/frv/profile-fr450.c`
- Purpose: FR450-specific timing model, mostly implemented as targeted overrides atop FR400/FR500 behavior.
- Important symbols/config: exported handlers are `frvbf_model_fr450_u_*`; most forward directly to FR400 or FR500 implementations, while a smaller set overrides latencies for `imul`, `idiv`, `gr_load`, `fr2gr`, and FR450-only media op `u_media_4_mclracca`.
- Dependencies/integration: includes `profile-fr400.h` and reuses FR400/FR500 model functions rather than maintaining a fully separate state machine.
- Integration role: acts as a thin compatibility layer mapping FR450 architectural timing differences onto shared machinery.
- Risks: two visible delegations look suspicious on their face: `frvbf_model_fr450_u_gr_load` pass 1 calls `frvbf_model_fr500_u_fr_load`, and `frvbf_model_fr450_u_fr_store` delegates to `frvbf_model_fr400_u_fr_load`; both names/comments suggest likely copy/paste mistakes unless the ABI is intentionally compatible. This file should be reviewed against generated instruction signatures or historical behavior.
- Study notes: start with the few non-forwarding functions; they define the actual FR450 deltas and explain why most of the file can reuse FR400/FR500 code.

## `sources/binutils-gdb/sim/frv/profile-fr500.c`
- Purpose: main FR500 family profiling/timing engine, also reused by the fictional `frv`, `simple`, and `tomcat` machine variants.
- Important symbols/config: `fr500_model_insn_before/after` manage rolling bitsets in `MODEL_FR500_DATA`; helper flags distinguish prior FR use as floating-point op vs media op vs complex CCR producer (`cur_fpop`, `cur_media`, `cur_cc_complex`). Exported handlers cover integer, load/store, floating-point, media, cache-control, barriers, and commit/clear instructions.
- Core modeling pattern: pass 1 waits on architectural/resource hazards (`vliw_wait_for_*`, `load_wait_for_*`, `handle_resource_wait`) and sometimes temporarily decreases busy counts to encode special short-latency reuse rules; pass 2 computes result availability using `update_*_latency`, `update_*_ptime`, cache requests, and resource latencies for divide/sqrt/media units.
- Dependencies/integration: deeply tied to `FRV_PROFILE_STATE`, `CPU_VLIW`, instruction attributes from `IDESC`/`CGEN_ATTR_VALUE`, cache objects (`CPU_INSN_CACHE`, `CPU_DATA_CACHE`), special registers such as `GNER`/`FNER`, and a large simulator helper surface for resource accounting.
- Integration role: this is the baseline timing model that other FR4xx/FR55x files inherit from or adapt; it also bridges instruction execution with cache maintenance side effects through `request_cache_invalidate/flush/preload/unlock`.
- Risks: very large hand-coded model with repeated hazard logic and architecture-table comments; subtle restore/adjust symmetry bugs would be hard to spot. Some behavior is intentionally encoded through magic constants (e.g. `+19`, `+3`, resource delays) with little local abstraction.
- Study notes: read in layers: lifecycle/reset helpers first, then a simple unit like `u_integer`, then one complex two-pass unit (`u_idiv` or `u_float_arith`), then media/cache-control families. The file effectively documents the simulator’s internal timing DSL.

## `sources/binutils-gdb/sim/frv/profile-fr500.h`
- Purpose: public declarations for FR500 profiling lifecycle and reset helpers.
- Important symbols: `fr500_model_insn_before`, `fr500_model_insn_after`, `fr500_reset_fr_flags`, `fr500_reset_cc_flags`.
- Dependencies/integration: consumed by FR500-family code; like the FR400 header, it relies on prior visibility of `SIM_CPU`/`INT`.
- Risks: minimal surface means most callable FR500 unit handlers must be declared elsewhere; readers should not assume this header is the full FR500 API.
- Study notes: useful mainly for understanding which per-VLIW hooks and state-reset entry points external code is expected to call directly.

## `sources/binutils-gdb/sim/frv/profile-fr550.c`
- Purpose: FR550-specific profiling/timing model with a different hazard taxonomy from FR500/FR400, again gated by `WITH_PROFILE_MODEL_P`.
- Important symbols/config: `MODEL_FR550_DATA` tracks prior FR load, FR complex stage 1/stage 2, CCR complex, and MMAC accumulator usage. Helpers such as `set_use_is_fr_load`, `set_use_is_fr_complex_1`, `set_use_is_fr_complex_2`, and `set_use_is_acc_mmac` drive reuse-sensitive latency adjustments. `REG_OVERLAP` prevents false busy-count manipulation on overlapping register ranges.
- Core modeling pattern: pass 1 is usually pure wait logic; pass 2 combines floating-point/media resource waits (`post_wait_for_float`, `post_wait_for_media`) with register reuse heuristics from Table 14-15 comments, then updates per-register latency and per-resource occupancy.
- Dependencies/integration: shares the same simulator substrate as FR500 but uses FR550-specific state and resource helpers (`update_media_resource_latency`, `update_float_resource_latency`, `adjust_acc_busy_for_mmac`). Some generic units still reuse FR500 implementations (`u_check`, `u_spr2gr`, `u_clrgr`, `u_commit`, etc.).
- Integration role: models a later FRV core where floating-point/media pipelines and accumulator interactions are more explicitly separated than in FR500; it is the clearest example in this subset of architecture-specific hazard specialization.
- Risks: many helpers manipulate overlapping multi-register ranges, so off-by-one or width mistakes would corrupt hazard accounting; the file mixes “reset flag” semantics with “mark specific producer class” semantics, which is easy to misread during maintenance.
- Study notes: start with the helper layer (`REG_OVERLAP`, `adjust_*`, `restore_*`) before reading unit handlers. The FR550 model is easier to follow if treated as a dataflow engine over prior-use bitsets plus resource timelines.
