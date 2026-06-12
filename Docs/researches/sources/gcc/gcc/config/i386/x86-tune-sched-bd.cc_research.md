# Research: sources/gcc/gcc/config/i386/x86-tune-sched-bd.cc

## Purpose
This file implements a Bulldozer-family dispatch-window model for GCC’s x86 scheduler. It tracks recently scheduled instructions inside a small rolling window and answers whether a candidate instruction fits AMD bdver1-4 dispatch constraints. The model is not a general scheduler by itself; it is an auxiliary legality and diagnostics layer used when `flag_dispatch_scheduler` is enabled.

## Important APIs/data structures
- Compile-time limits define the modeled hardware envelope: `DISPATCH_WINDOW_SIZE`, `MAX_DISPATCH_WINDOWS`, `MAX_INSN`, `MAX_IMM`, `MAX_IMM_SIZE`, `MAX_IMM_32`, `MAX_IMM_64`, `MAX_LOAD`, and `MAX_STORE`.
- `enum dispatch_group` classifies instructions into load/store/immediate/branch/compare/jcc-related buckets that drive restriction counting.
- `enum insn_path` models decode/uop path width as single, double, or multi-path, using the `amdfam10_decode` attribute.
- `sched_insn_info` records one scheduled instruction’s RTL pointer, group, path, byte length, and immediate-byte contribution.
- `dispatch_windows` is the core rolling-state structure. It tracks counts for instructions, uops, bytes, immediates, loads, stores, a violation flag, and linked-list adjacency between up to two active windows.
- `imm_info` is a small accumulator used while walking RTL to count immediates.
- Exported entry points are `ix86_bd_do_dispatch(rtx_insn *insn, int mode)` and `ix86_bd_has_dispatch(rtx_insn *insn, int action)`.

## Control flow
- Initialization begins with `ix86_bd_do_dispatch(..., DISPATCH_INIT)`, which calls `init_dispatch_sched`, allocates two `dispatch_windows` containers, and zeroes them through `init_window`.
- As instructions are scheduled, `ix86_bd_do_dispatch(..., ADD_TO_DISPATCH_WINDOW)` calls `add_to_dispatch_window`:
  - Ignores unscheduled/non-recognized instructions where `INSN_CODE(insn) < 0`.
  - Derives instruction size via `ix86_min_insn_size`, path via `get_attr_amdfam10_decode`, and restriction group via `get_insn_group`.
  - Decides whether the current window is full or the instruction does not fit using `fits_dispatch_window`.
  - Switches between window 0 and window 1 with `allocate_next_window` and ends/restarts windows with `process_end_window` when byte or branch boundaries are reached.
  - Commits the instruction through `add_insn_window`, updating counts for bytes, uops, immediates, loads, and stores and marking `violation` if the addition breaks dispatch rules.
- Immediate accounting flows through `find_constant`, `get_num_immediates`, and `has_immediate`, which walk RTL subexpressions and distinguish 32-bit versus 64-bit immediate usage.
- Legality queries flow through `ix86_bd_has_dispatch`:
  - Returns `true` for `IS_DISPATCH_ON` only on `BDVER1`-`BDVER4` targets when `flag_dispatch_scheduler` is enabled.
  - Delegates `IS_CMP`, `DISPATCH_VIOLATION`, and `FITS_DISPATCH_WINDOW` to the internal helper logic.
- Debug helpers can print window contents and ready-list dispatch metadata for tracing.

## Dependencies
- Depends on GCC RTL, attribute, and scheduler internals from `rtl.h`, `insn-attr.h`, `target.h`, `rtl-iter.h`, and `sched-int.h`.
- Uses target-specific attribute queries such as `get_attr_memory`, `get_attr_type`, and `get_attr_amdfam10_decode`.
- Uses `ix86_min_insn_size` and `x86_64_immediate_operand` to tie dispatch decisions to encoded size and operand classification.
- Assumes dispatcher action constants such as `DISPATCH_INIT`, `ADD_TO_DISPATCH_WINDOW`, `IS_DISPATCH_ON`, and `FITS_DISPATCH_WINDOW` are defined elsewhere in the backend.

## Integration points
- The scheduler can ask this file whether a candidate compare fits the current modeled dispatch window and whether any prior scheduling step caused a violation.
- The instruction classifier bridges instruction attributes to scheduling constraints: memory type, compare type, branch form, prefetch, immediates, and decode path all feed the same window model.
- The debug functions are useful during backend tuning because they expose the exact per-window state that caused a fit failure or violation.
- The model is CPU-gated to Bulldozer-family targets, so other x86 tunings can share the scheduler without paying for this logic.

## Risks
- The modeled machine is heavily simplified: only two rolling windows are tracked even though `MAX_DISPATCH_WINDOWS` is defined as three, which suggests either a stale constant or intentionally reduced implementation scope.
- `disp_cmp` and `disp_jcc` are intentionally forced late by `fits_dispatch_window`, which is useful for pairing but can become fragile if upstream scheduling strategy changes.
- Immediate counting walks raw RTL and treats several constant node kinds similarly. If new constant forms appear, dispatch pressure from immediates may be undercounted.
- Window transitions depend on exact encoded byte lengths and uop-path classifications. Any drift in `ix86_min_insn_size` or `amdfam10_decode` attributes changes behavior substantially.
- The violation model is sticky per window and not a proof of optimality; it is a heuristic check, not a complete hardware simulator.

## Test/build signals
- Build signal: structural changes in instruction attributes or dispatch action enums should surface quickly as compile failures here.
- Behavioral signal: `debug_dispatch_window`, `debug_ready_dispatch`, and `ix86_bd_has_dispatch(..., DISPATCH_VIOLATION)` expose whether the window model is being populated as expected.
- Regression signal: scheduling tests for `-mtune=bdver*` with `-fdispatch-scheduler` should show different instruction ordering or acceptance decisions when this file changes.
- Performance signal: the real validation is code quality on Bulldozer-family workloads, especially around loads/stores, large immediates, and branch/compare packing near dispatch-window boundaries.
