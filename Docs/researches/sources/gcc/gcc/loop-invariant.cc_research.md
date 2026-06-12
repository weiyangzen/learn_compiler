# Research: sources/gcc/gcc/loop-invariant.cc

## Purpose
`loop-invariant.cc` implements RTL-level loop invariant motion (LICM). It focuses on comparatively simple invariants that remain after earlier GIMPLE passes, especially arithmetic and address computations, and hoists profitable ones out of loops.

## Important APIs/data structures
- Exported entry point: `move_loop_invariants()`.
- Per-loop state: `class loop_data` tracks outermost exits, whether the loop contains calls, register references, live registers, and max register pressure by class.
- Dataflow model:
  `struct use`,
  `struct def`,
  and `struct invariant` capture use sites, unique reaching definitions, invariant identity/equivalence, movement decisions, costs, dependencies, and replacement registers.
- Expression deduplication:
  `struct invariant_expr_entry` plus `invariant_expr_hasher` and the invariant hash table merge equivalent invariant computations.
- Major internal stages include:
  `find_defs`,
  `find_exits`,
  `find_invariants`,
  `merge_identical_invariants`,
  `find_invariants_to_move`,
  `move_invariant_reg`,
  `move_invariants`,
  `calculate_loop_reg_pressure`,
  and `move_single_loop_invariants`.

## Control flow
`move_loop_invariants` prepares DF state, optionally computes IRA pressure information, and processes loops from innermost outward. For each loop, `move_single_loop_invariants` initializes invariant-tracking storage, discovers candidate defs and uses, classifies invariants and their dependencies, merges equivalent expressions, estimates profitability under register-pressure constraints, and then hoists selected invariants to the preheader. Hoisting may either move the original defining insn or introduce a temporary pseudo and rewrite dominated uses. After each loop the pass rescans/updates dataflow, frees invariant metadata, and finally releases loop auxiliary pressure data.

## Dependencies
- Dataflow and RTL analysis: `df.h`, `rtl.h`, `rtl-iter.h`, `recog.h`.
- Loop/CFG infrastructure: `cfghooks.h`, `cfgrtl.h`, `cfgloop.h`.
- Register allocation pressure modeling: `ira.h`, `regs.h`, `insn-config.h`.
- Backend/expression helpers: `backend.h`, `target.h`, `expr.h`, `tm_p.h`.
- Diagnostics/debugging: `dumpfile.h`.

## Integration points
- Invoked by the `loop2_invariant` pass defined in `loop-init.cc`.
- Depends on established loop preheaders and valid dominance/dataflow information.
- Coordinates with IRA by optionally using pressure classes to limit hoisting that would worsen register pressure.
- Leaves more complex memory/call-related motion to other passes rather than trying to subsume all LICM cases.

## Risks
- The pass is algorithmically complex and stateful; errors in dominance, DF chains, or deferred rescans can silently miscompile.
- It explicitly avoids many hard cases, so performance wins are conservative and may miss profitable memory-related invariants.
- Register-pressure heuristics are target-sensitive and can trade compile time for modest code-quality changes.
- Debug-note preservation is delicate; the pass already contains repair logic for invalidated debug uses and `REG_EQUAL` notes.

## Test/build signals
- Extensive dump output exists for discovered invariants, equivalence classes, movement decisions, and loop pressure.
- The pass runs verification hooks such as `checking_verify_flow_info()` and depends on DF verification TODOs in pass wiring.
- Bootstrap/regression coverage should include both optimization and debug-info tests because this pass rewrites defs, uses, and notes.
