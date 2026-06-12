# Research: sources/gcc/gcc/loop-doloop.cc

## Purpose
`loop-doloop.cc` performs RTL doloop optimization: it recognizes counted loops and rewrites them to use target-specific low-overhead loop instructions such as count-register branch patterns.

## Important APIs/data structures
- `doloop_condition_get(rtx_insn *)` is the key pattern recognizer. It validates backend-generated doloop RTL and extracts a canonical loop-termination condition.
- `doloop_optimize_loops()` is the exported pass entry point.
- Internal helpers:
  `doloop_valid_p(...)`,
  `add_test(...)`,
  `doloop_simplify_count(...)`,
  `doloop_modify(...)`,
  `record_reg_sets(...)`,
  and `doloop_optimize(...)`.
- Core external data structure: `niter_desc`, which describes loop iteration counts and assumptions.

## Control flow
For each eligible loop, `doloop_optimize` initializes IV analysis, fetches the simple-loop descriptor, rejects unsupported/infinite/too-cheap loops, asks the backend whether doloops are profitable, and requests a target-generated `doloop_end` sequence. It then validates that sequence with `doloop_condition_get`, checks that the new RTL does not clobber live registers, and calls `doloop_modify` to rewrite the loop. `doloop_modify` deletes the original latch jump, initializes the counter in the preheader, optionally inserts `doloop_begin`, emits the backend doloop sequence at loop end, repairs edges/notes/probabilities, and handles “no loop” assumption guards when needed.

## Dependencies
- RTL and CFG infrastructure: `rtl.h`, `cfghooks.h`, `cfgloop.h`, `cfgrtl.h`, `emit-rtl.h`, `dojump.h`, `expr.h`.
- Loop analysis: `loop-unroll.h`, `df.h`, IV/niter support reached through included loop headers.
- Target hooks: `target.h`, `targhooks.h`, notably `targetm.can_use_doloop_p`, `targetm.gen_doloop_end`, `targetm.invalid_within_doloop`, and `targetm.gen_doloop_begin`.
- Diagnostics/debugging: `dumpfile.h`.

## Integration points
- Invoked by the RTL doloop pass wiring in `loop-init.cc`.
- Sits after loop discovery and before later RTL cleanup, relying on valid loop descriptors and dataflow facts.
- Depends heavily on backend machine descriptions; the optimization is only as capable as target hook implementations.

## Risks
- Pattern recognition is target-fragile: a backend can generate a seemingly valid doloop sequence that this file still fails to canonicalize.
- Profitability and safety rely on iteration-count estimation and liveness data; stale or partial DF information can cause missed opportunities or hazards.
- The code contains special handling for target-specific shapes like IA-64 and Arm/MVE, which increases maintenance complexity.
- Assumption handling and preheader splitting alter CFG/dominators, so downstream passes depend on those repairs being correct.

## Test/build signals
- Rich `dump_file` tracing documents why loops were rejected or rewritten.
- Assertions and `gcc_unreachable()` guard expected RTL forms.
- Successful behavior is validated indirectly by target regression suites covering count-register loops and by post-pass loop-structure verification.
