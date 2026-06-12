# Research: sources/gcc/gcc/gcse.h

## Purpose

`gcse.h` is the public interface for GCC's RTL GCSE implementation. It exposes the target-specific state needed by `gcse.cc`, plus a minimal set of cross-file entry points used by the rest of the compiler.

## Important APIs/data structures

- `struct target_gcse`
  - `x_can_copy[(int) NUM_MACHINE_MODES]`: per-machine-mode capability table indicating whether `(set (reg) (reg))` copies are supported.
  - `x_can_copy_init_p`: initialization guard so the capability table is computed once.
- `default_target_gcse`: process-global default instance.
- `this_target_gcse`: active target-specific instance when `SWITCHABLE_TARGET` is enabled; otherwise a macro aliases it to `&default_target_gcse`.
- `void gcse_cc_finalize(void)`: reset hook used when GCC is rerun inside the same process.
- `bool gcse_or_cprop_is_too_expensive(const char *)`: shared cost/scale guard for disabling GCSE or copy propagation on pathological functions.
- `rtx_insn *insert_insn_end_basic_block(rtx_insn *, basic_block)`: exported insertion helper that appends a generated instruction sequence at a legal end-of-block position.

## Control flow

- This header does not implement behavior itself; it defines the state and entry points that `gcse.cc` provides.
- Consumers use `this_target_gcse` to query or initialize target copy capabilities before GCSE emits copy instructions.
- Other GCC components can call the exported helpers to:
  - finalize GCSE state during global compiler shutdown/reset
  - avoid running expensive global optimizations on oversized CFGs
  - insert generated RTL near the end of a basic block using GCSE's placement rules

## Dependencies

- Relies on GCC-wide types already being visible to includers:
  - `NUM_MACHINE_MODES`
  - `rtx_insn`
  - `basic_block`
- Depends on `SWITCHABLE_TARGET` configuration to decide whether `this_target_gcse` is a variable or a macro alias.

## Integration points

- Included by `gcse.cc` and any other GCC source needing GCSE hooks or target state.
- `target_gcse` participates in GCC's switchable-target pattern, matching how other backend subsystems keep per-target mutable state.
- `gcse_cc_finalize` is part of GCC's process-lifecycle cleanup path.
- `insert_insn_end_basic_block` provides a reusable bridge from generic RTL-manipulating code into GCSE's careful end-of-block insertion rules.

## Risks

- The header assumes includers already have the right core GCC type declarations in scope; misuse or include-order drift would break compilation.
- `x_can_copy` is mutable shared state, so incorrect initialization timing or target switching bugs could cause GCSE to make unsafe copy assumptions.
- Because this is a narrow interface, behavior changes in `gcse.cc` can affect external callers without any type-level indication beyond these declarations.

## Test/build signals

- Primary signal is successful compilation of `gcse.cc` and any other includers after changes to GCC core types or target-state conventions.
- Runtime validation is indirect: passes that depend on `x_can_copy` and `insert_insn_end_basic_block` must continue to generate valid RTL and survive GCC's RTL verification and regression tests.
- Same-process compiler rerun scenarios exercise `gcse_cc_finalize`; failures would likely appear as stale-state bugs rather than isolated unit-test failures.
