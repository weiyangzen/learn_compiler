# Research: sources/gcc/gcc/rtl-ssa/insn-utils.h

## Purpose
- Provides tiny inline comparison helpers for instruction ordering in RTL SSA.

## Important APIs/Data Structures
- `earlier_insn(insn1, insn2)`: returns whichever instruction appears first in function reverse postorder.
- `later_insn(insn1, insn2)`: returns whichever instruction appears later in function reverse postorder.

## Control Flow
- Both helpers delegate entirely to `insn_info::operator<`.
- They are intended as convenience wrappers so callers can clamp or propagate instruction bounds without repeating compare logic.

## Dependencies
- Depends only on `insn_info` ordering semantics from `insns.h`.

## Integration Points
- Used by change verification and placement code to merge movement constraints.
- Acts as a thin readability layer over direct `insn_info` comparisons in other RTL SSA files.

## Risks
- The helpers are only as correct as `insn_info` ordering, including the order-node fallback when program points tie.
- Because they are inline and trivial, misuse is more likely to be semantic than mechanical, such as applying them across instructions whose ordering assumptions are invalidated by pending edits.

## Test/Build Signals
- There are no dedicated checks here; correctness is exercised transitively by every caller that manipulates movement ranges.
- Compile-time integration is important because these helpers are header-only and must stay synchronized with `insn_info` ordering operators.
