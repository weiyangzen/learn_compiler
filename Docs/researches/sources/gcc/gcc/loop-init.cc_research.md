# Research: sources/gcc/gcc/loop-init.cc

## Purpose
`loop-init.cc` owns shared loop-optimizer lifecycle logic and wires the RTL loop pass family into GCC’s pass manager. It initializes loop structures, repairs them after CFG changes, finalizes them, and exposes pass factories for loop2 subpasses.

## Important APIs/data structures
- Core exported routines:
  `loop_optimizer_init(unsigned flags)`,
  `loop_optimizer_finalize(function *fn, bool clean_loop_closed_phi)`,
  and `fix_loop_structure(bitmap changed_bbs)`.
- Internal helper:
  `apply_loop_flags(unsigned flags)` canonicalizes or records requested loop properties such as preheaders, simple latches, irreducible-region marking, and recorded exits.
- Pass wiring:
  `make_pass_loop2`,
  `make_pass_rtl_loop_init`,
  `make_pass_rtl_loop_done`,
  `make_pass_rtl_move_loop_invariants`,
  `make_pass_rtl_unroll_loops`,
  and `make_pass_rtl_doloop`.
- `pass_data_*` descriptors define pass names, timing vars, required/destroyed properties, and TODO flags.

## Control flow
`loop_optimizer_init` either discovers loops from scratch or refreshes an existing loop forest after ensuring dominators and clearing stale state. It then applies requested loop properties and verifies/dumps the result. `fix_loop_structure` is the repair path after CFG mutations: it removes dead loops from the tree, reruns discovery in place, marks changed blocks if requested, frees deleted loop objects, resets cached scalar-evolution data when needed, reapplies loop-state flags, and verifies the result. `loop_optimizer_finalize` releases recorded exits and iteration estimates, either downgrades preserved loop metadata or fully frees the loop forest, then clears loop fathers on basic blocks. The rest of the file binds these services to individual RTL passes and their gates.

## Dependencies
- Loop/CFG infrastructure: `cfgloop.h`, `cfghooks.h`, `cfgcleanup.h`, `tree-cfgcleanup.h`.
- Dataflow and register state: `df.h`, `regs.h`.
- Pass manager/types: `tree-pass.h`.
- Loop analyses/consumers: `tree-ssa-loop-niter.h`, `tree-scalar-evolution.h`, `loop-unroll.h`.
- Backend/RTL context: `backend.h`, `target.h`, `rtl.h`, `tree.h`.

## Integration points
- Central coordination point for multiple loop transforms, including invariant motion, unrolling, and doloop conversion.
- Depends on global function state such as `current_loops`, `cfun`, dominance info, and loop property bits.
- Exports pass factories used by the broader GCC pass pipeline.

## Risks
- The file manages shared global/compiler-function loop state, so ordering mistakes can destabilize multiple passes at once.
- `fix_loop_structure` has to reconcile deleted loops, rediscovered loops, and cached analyses; stale state bugs here would be systemic.
- Pass gates intentionally tear down preserved loop state when the loop superpass is skipped, so incorrect gating can change later optimizer behavior.

## Test/build signals
- Uses `checking_verify_loop_structure()` and related verification hooks aggressively.
- Emits useful dump output for loop discovery and structural repair when dump flags are enabled.
- Build/regression signals are broad: many loop-related tests will fail if lifecycle state handling regresses.
