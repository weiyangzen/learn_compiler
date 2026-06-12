# Research: sources/gcc/gcc/regs.h

## Purpose
`regs.h` is a central header for GCC's register metadata at RTL time. It declares global per-register accounting arrays, convenience macros and inline helpers for pseudo and hard registers, caller-save and target-register tables, and the public APIs implemented by `regstat.cc`. In practice it is the shared vocabulary used by allocation, scheduling, reload, and post-allocation optimization passes.

## Important APIs/data structures
- Global counters and limits:
  - `extern int max_regno`
  - `extern short *reg_renumber`
  - `extern int caller_save_needed`
- `struct regstat_n_sets_and_refs_t`
  - Holds `sets` and `refs` counts for `REG_N_SETS` / `REG_N_REFS`.
  - Backed by `extern regstat_n_sets_and_refs_t *regstat_n_sets_and_refs`.
- `struct reg_info_t`
  - Holds `freq`, `deaths`, `calls_crossed`, and `basic_block`.
  - Backed by `extern reg_info_t *reg_info_p` and `extern size_t reg_info_p_size`.
- Statistics and lifecycle APIs from `regstat.cc`:
  - `regstat_init_n_sets_and_refs()`, `regstat_free_n_sets_and_refs()`
  - `regstat_compute_ri()`, `regstat_free_ri()`
  - `regstat_get_setjmp_crosses()`
  - `regstat_compute_calls_crossed()`, `regstat_free_calls_crossed()`
  - `dump_reg_info(FILE *)`
- High-use macros and inline helpers:
  - `REG_N_REFS`, `REG_N_SETS`, `REG_FREQ`, `REG_N_DEATHS`, `REG_N_CALLS_CROSSED`, `REG_BASIC_BLOCK`
  - `PSEUDO_REGNO_MODE`, `PSEUDO_REGNO_SIZE`, `PSEUDO_REGNO_BYTES`
  - `REG_FREQ_FROM_BB(bb)` for converting CFG frequencies into register-frequency units
  - hard-register occupancy helpers: `hard_regno_nregs`, `end_hard_regno`, `add_to_hard_reg_set`, `remove_from_hard_reg_set`, `in_hard_reg_set_p`, `overlaps_hard_reg_set_p`, `add_range_to_hard_reg_set`, `remove_range_from_hard_reg_set`, `range_overlaps_hard_reg_set_p`, `range_in_hard_reg_set_p`
- `struct target_regs`
  - Target-specific tables for hard-register widths by mode, widest storable raw mode, per-mode availability, class/mode membership, direct load/store capability, and memory float-extend support.
  - Exposed through `default_target_regs` and `this_target_regs`, then re-exported as macros like `hard_regno_max_nregs`, `reg_raw_mode`, `have_regs_of_mode`, `contains_reg_of_mode`, and related names.

## Control flow
- The header mostly defines data access rather than execution flow, but it encodes important lifecycle assumptions:
  - Passes that need standalone `REG_N_SETS` / `REG_N_REFS` snapshots must call `regstat_init_n_sets_and_refs()` before using the macros and `regstat_free_n_sets_and_refs()` afterward.
  - Passes that need `REG_FREQ`, `REG_N_DEATHS`, `REG_N_CALLS_CROSSED`, or `REG_BASIC_BLOCK` must call `regstat_compute_ri()` or `regstat_compute_calls_crossed()` first, then free the array afterward.
  - Inline hard-register helpers rely on `this_target_regs->x_hard_regno_nregs` being initialized for the active target.
- `REG_FREQ_FROM_BB(bb)` embeds GCC's execution-frequency policy directly in the interface: optimize-for-size or zero-profiled functions collapse to a uniform weight, otherwise basic-block counts are scaled into `REG_FREQ_MAX`.

## Dependencies
- Depends on core RTL concepts such as `rtx`, machine modes, `regno_reg_rtx`, `UNITS_PER_WORD`, and `FIRST_PSEUDO_REGISTER`.
- Depends on CFG and function state through `cfun`, `BB_FREQ_MAX`, and `optimize_function_for_size_p(cfun)`.
- Depends on target configuration through `SWITCHABLE_TARGET`, `MAX_MACHINE_MODE`, `N_REG_CLASSES`, `NUM_MACHINE_MODES`, and optional hooks/macros like `REGMODE_NATURAL_SIZE` and `HARD_REGNO_CALLER_SAVE_MODE`.
- `reg_is_parm_p`, `reg_preferred_class`, `reg_alternate_class`, and other related register services live elsewhere but are designed to consume the state defined here.

## Integration points
- Included broadly across RTL passes that need register counts, liveness-derived heuristics, or hard-register set manipulation.
- `regrename.cc` uses the hard-register helpers and `REG_*` accessors from this header to reason about conflict ranges and update `df_regs_ever_live`.
- Allocation and reload code use `reg_renumber`, pseudo size/mode helpers, and caller-save selection macros.
- Scheduler and diagnostics code consume `dump_reg_info()` and `REG_N_CALLS_CROSSED`.
- The `target_regs` table is the bridge between generic RTL code and backend-specific register-width / mode-acceptance facts.

## Risks
- Much of the interface is macro-based and assumes backing storage has already been allocated. Using `REG_N_REFS`, `REG_FREQ`, or similar without the corresponding `regstat_*` setup is unsafe.
- `reg_info_p` serves multiple purposes: full register info and calls-crossed-only mode share the same array shape. Callers must know which lifecycle function populated it.
- Target-register facts are mutable through `this_target_regs`; incorrect target initialization can corrupt many consumers at once.
- Several helpers assume hard-register numbers are valid and contiguous for the required mode width. Wrong mode or stale `regno_reg_rtx` information can lead to incorrect set reasoning.

## Test/build signals
- Build signal is high fan-out: any signature or layout change here affects many RTL passes and target backends immediately.
- Runtime signal comes from passes that compute and dump register statistics, perform reload/caller-save selection, or test hard-register overlap helpers.
- The heavy use of inline helpers means many regressions will appear as widespread behavioral changes rather than localized link errors.
