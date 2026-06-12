# Research: sources/gcc/gcc/rtl-ssa/functions.h

## Purpose
- Declares `function_info`, the central owner of RTL SSA state for one GCC `function`.
- Exposes the public query and mutation API while also documenting the major internal subsystems that maintain defs, uses, instructions, blocks, phis, and deferred CFG updates.

## Important APIs/Data Structures
- Public traversal/query surface:
- `ebbs`, `bbs`, `all_insns`, `nondebug_insns`, `mem_defs`, `reg_defs`, `bb(index)`.
- Availability/dataflow queries:
- `is_single_dominating_def`, `single_dominating_def`, `find_def`, `find_use`, `remains_available_at_insn`, `remains_available_on_exit`, `make_uses_available`.
- Change-construction and commit API:
- `create_set`, `create_use`, `create_insn`, `new_change_attempt`, `add_regno_clobber`, `verify_insn_changes`, `change_insns`, `change_insn`, `reparent_use`, `perform_pending_updates`.
- Private state:
- persistent block/insn/def arrays, main and temporary obstacks, temporary access builders, free-phi cache, and deferred CFG-update queues.

## Control Flow
- The header documents the expected lifecycle:
- Construct a `function_info` from a `function *`, which builds full SSA state.
- Use public iterators and lookup helpers for analysis and transformation.
- For rewrites, allocate temporary objects under `new_change_attempt`, recognize and verify changes, then commit them with `change_insns`.
- If committed changes may alter control flow, call `perform_pending_updates` and then rebuild SSA/dominance as required.

## Dependencies
- Integrates every major RTL SSA subtype: accesses, instructions, blocks, and change descriptors.
- Depends on GCC core RTL, DF, CFG, and obstack infrastructure through types such as `function`, `basic_block`, `bitmap`, `obstack`, `HARD_REG_SET`, and the iterator/list utilities.

## Integration Points
- This is the subsystem’s main external API; the rest of the listed files mostly exist to implement methods declared here.
- Optimization passes use this interface to ask dominance/availability questions and to perform instruction rewrites without manually editing SSA def/use chains.
- Deferred-update bitmaps and queues connect instruction-local edits to later CFG maintenance.

## Risks
- `function_info` owns a large amount of mutable coupled state; callers must stay inside its API rather than caching raw structural assumptions across mutations.
- The public change API is powerful enough to express invalid states temporarily, so callers must respect the intended recognition/verification/commit sequence.
- The class intentionally separates “SSA still valid” from “CFG and dominance still valid”; forgetting the second half after `perform_pending_updates` would leave analyses stale.

## Test/Build Signals
- The API surface includes dedicated verification and dump hooks rather than relying on ad hoc callers, which is a strong sign of intended invariant checking.
- Many private helpers are split into clear subsystems (`blocks`, `insns`, `changes`, phi simplification), making compile/link integration across the listed files itself a useful build signal.
- The free-phi cache, temp obstack, and deferred-update queues point to performance-sensitive repeated use, so stress tests likely exercise allocation and mutation paths heavily.
