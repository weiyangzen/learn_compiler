# Research: sources/gcc/gcc/rtl-ssa/movement.cc

## Purpose
This source file provides the out-of-line implementation of the top-level RTL SSA instruction-mobility predicate `can_move_insn_p`. It is intentionally small: the detailed movement-range logic lives in `movement.h`, while this file answers the first gate of whether an instruction is movable at all.

## Important APIs and data structures
- `rtl_ssa::can_move_insn_p(insn_info *)` is the only exported function in this file.
- It uses `insn_info::rtl()` to inspect the underlying `rtx_insn`.
- It delegates safety checks to core RTL predicates `control_flow_insn_p` and `may_trap_p`, with `PATTERN (insn->rtl())` extracting the semantic body.

## Control flow
- The function is a single boolean conjunction:
  1. Reject control-flow instructions outright.
  2. Reject instructions whose pattern may trap.
  3. Accept the remainder.
- There is no range analysis or SSA reasoning here; this is a coarse early filter before the movement templates in `movement.h` tighten the legal insertion range.

## Dependencies
- Includes general GCC backend headers plus `rtl.h`, `df.h`, `rtl-ssa.h`, `rtl-ssa/internals.h`, and `rtl-ssa/internals.inl`.
- Depends on RTL classification logic from the generic backend rather than on any file-local helper.

## Integration points
- `movement.h` declares this routine and uses it as the semantic "can this instruction ever move?" predicate that callers should consult before invoking finer-grained movement restriction logic.
- Passes that perform scheduling, rematerialization, or SSA-based instruction relocation can use this function as a cheap precheck before building `insn_change` objects or computing move ranges.

## Risks
- The predicate is intentionally conservative but narrow. It does not consider memory ordering, register interference, or call clobbers; callers must not mistake success here for proof that a specific move is legal.
- The trap check depends on `may_trap_p(PATTERN(...))`, so any missing trap annotation in RTL patterns would incorrectly widen movement opportunities.

## Test/build signals
- The file has no direct tests. Confidence comes from callers that exercise instruction motion and from the generic RTL build/test surface.
- Its tiny API surface means compile success and downstream behavioral tests are the primary signals; failures would likely appear as illegal code motion rather than immediate unit-test breakage.
