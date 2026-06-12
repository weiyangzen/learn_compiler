# Research: sources/gcc/gcc/config/aarch64/aarch64-tuning-flags.def

## Purpose
This file defines the extra AArch64 tuning flags that can be enabled on top of base tuning models. It is a table-driven source used to generate internal tuning-option identifiers and friendly names, plus one baseline bitmask macro that groups a subset of options considered broadly suitable for modern cores.

## Important APIs/Data Structures
- The consumer must define `AARCH64_EXTRA_TUNING_OPTION(name, internal_name)` before including the file.
- The table includes options such as:
  - `rename_fma_regs`
  - `cheap_shift_extend`
  - `cse_sve_vl_constants`
  - `matched_vector_throughput`
  - `avoid_cross_loop_fma`
  - `fully_pipelined_fma`
  - `avoid_ldapur`
  - `avoid_pred_rmw`
  - `cheap_fpmr_write`
  - `dispatch_sched`
  - `narrow_gp_writes`
- `AARCH64_EXTRA_TUNE_BASE` is a composed macro selecting `CHEAP_SHIFT_EXTEND`, `FULLY_PIPELINED_FMA`, and `NARROW_GP_WRITES` as a default baseline.
- Comments next to some entries encode semantic intent, especially for shift/extend cost modeling, predicate register reuse, and FPMR write strategy.

## Control Flow
The file itself is declarative. The effective control flow is:

1. A consumer defines `AARCH64_EXTRA_TUNING_OPTION` to emit enum constants, bit positions, parser tables, or documentation structures.
2. Inclusion expands each option into consumer-specific output.
3. `AARCH64_EXTRA_TUNE_BASE` composes a default bitmask from selected generated symbols.
4. The file undefines `AARCH64_EXTRA_TUNING_OPTION` at the end to prevent macro leakage.

Unlike `aarch64-tuning-enums.def`, this file also embeds one policy decision directly in the shared table via the `AARCH64_EXTRA_TUNE_BASE` macro.

## Dependencies
- No direct includes.
- Depends on an includer-provided `AARCH64_EXTRA_TUNING_OPTION` macro.
- Assumes generated symbols such as `AARCH64_EXTRA_TUNE_CHEAP_SHIFT_EXTEND` and `AARCH64_EXTRA_TUNE_NARROW_GP_WRITES` exist in the inclusion context where `AARCH64_EXTRA_TUNE_BASE` is used.
- The option comments imply integration with scheduler, register-allocation, FMA formation, SVE constant handling, and load/store instruction selection logic elsewhere in the backend.

## Integration Points
- Feeds the AArch64 tuning subsystem with a normalized list of optional backend heuristics.
- Connects directly to code-generation decisions involving FMA scheduling, shift/extend cost modeling, SVE VL constant CSE, predicate register reuse, FPMR update strategy, and GP write narrowing.
- The friendly string names suggest integration with user- or file-configurable tuning descriptions, likely through parser/printer code that consumes the same option set.

## Risks
- The file mixes pure data entries with the baseline macro `AARCH64_EXTRA_TUNE_BASE`; if symbol naming conventions change, the base macro can break separately from the option list.
- Backend behavior for several flags is nuanced. For example, `cheap_fpmr_write` changes a tradeoff between unconditional `msr` and guarded write sequences, so misapplication could hurt predictable hot paths.
- Some option descriptions are architecture- and microarchitecture-sensitive. If a flag is enabled too broadly, the resulting heuristics may regress performance on cores that do not match the intended assumptions.
- The shared-table pattern reduces duplication, but any consumer that bypasses it can drift from the official option vocabulary.

## Test/Build Signals
- Successful generation and compilation of tuning-related enums/bitmasks is the first signal that the inclusion contract still holds.
- Performance-sensitive tests are more relevant than pure correctness tests for many flags, especially `dispatch_sched`, `avoid_cross_loop_fma`, and `matched_vector_throughput`.
- Unit or parser tests should at minimum verify that every friendly name maps to a generated internal identifier and that `AARCH64_EXTRA_TUNE_BASE` expands cleanly in the contexts that use it.
