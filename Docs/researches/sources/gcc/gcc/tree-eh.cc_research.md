# Research: sources/gcc/gcc/tree-eh.cc

## Purpose
This file is GCC’s main tree/GIMPLE exception-handling transformation unit. It records statement-to-EH-region mappings, lowers structured EH constructs (`TRY`, `CATCH`, `FINALLY`, `EH_FILTER`, `RESX`, `EH_DISPATCH`) into explicit control flow and runtime calls, reasons about trapping/throwing behavior, cleans up unreachable handlers and empty EH scaffolding, and registers several EH-related optimization and lowering passes.

## Important APIs/Data Structures
- EH statement mapping:
  - `add_stmt_to_eh_lp_fn`, `remove_stmt_from_eh_lp_fn`, `lookup_stmt_eh_lp_fn`
  - backed by `function::eh->throw_stmt_table`
- Finally-tree analysis:
  - `treemple` union stores either tree or gimple identity
  - `finally_tree_node`
  - `finally_tree_hasher`
  - `finally_tree` hash table used to detect control flow leaving `try_finally` regions
- Global lowering state:
  - `eh_seq` accumulates emitted EH support code appended after body lowering
  - `eh_region_may_contain_throw_map` tracks region-level throw potential
- Pass entry points:
  - `make_pass_lower_eh`
  - `make_pass_refactor_eh`
  - `make_pass_lower_resx`
  - `make_pass_lower_eh_dispatch`
  - `make_pass_cleanup_eh`
- Verification/debug helpers:
  - `verify_eh_edges`
  - `verify_eh_dispatch_edge`

## Control Flow
- Early helpers maintain the mapping from potentially throwing GIMPLE statements to landing-pad or `MUST_NOT_THROW` region numbers.
- `collect_finally_tree_1` and `collect_finally_tree` walk the original GIMPLE body to build parent links for `GIMPLE_TRY_FINALLY` regions and labels.
- `outside_finally_tree` consults that table to decide whether a jump escapes a finally region.
- `pass_lower_eh::execute` drives the first major lowering stage:
  - gather finally-tree information
  - lower structured EH constructs recursively via `lower_eh_constructs_1/2`
  - append synthesized `eh_seq`
  - install a language EH personality if one is needed but not already set
- Mid-file helpers lower specific structures:
  - `lower_try_finally_*` chooses among duplication, redirection, one-destination, and switch-based strategies
  - `lower_catch`, `lower_eh_filter`, `lower_eh_must_not_throw`, and `lower_cleanup` convert higher-level EH nodes into region/CFG form
  - goto queue helpers rewrite escaping gotos and returns through finally cleanups
- CFG/EH edge creation and mutation helpers then connect the lowered representation:
  - `make_eh_dispatch_edges`
  - `make_eh_edge`
  - `redirect_eh_edge`
  - `redirect_eh_dispatch_edge`
- Trap/throw analysis helpers (`operation_could_trap_p`, `tree_could_trap_p`, `stmt_could_throw_p`, `stmt_can_throw_external`, etc.) are used by optimizers and verifiers to decide whether EH edges are required.
- Later passes progressively simplify:
  - `pass_refactor_eh` removes redundant nested EH patterns such as double-finally structures
  - `pass_lower_resx` rewrites `RESX` to runtime calls, edge rewrites, or trap/failure blocks
  - `pass_lower_eh_dispatch` rewrites dispatch blocks, manages clobber sinking, and can invalidate dominance
  - `pass_cleanup_eh` removes unreachable handlers, unsplits EH edges, cleans empty EH landing-pad structure, and drops unnecessary personality routines

## Dependencies
- Core GIMPLE/CFG/EH infrastructure: `gimple.h`, `tree-cfg.h`, `cfghooks.h`, `cfganal.h`, `cfgcleanup.h`, `except.h`.
- SSA and IPA helpers: `ssa.h`, `tree-into-ssa.h`, `tree-ssa.h`, `cgraph.h`.
- Runtime/builtin support: `calls.h`, `backend.h`, `asan.h`.
- Front-end hooks and attributes: `langhooks.h`, `attribs.h`, `gimplify.h`.
- Pass framework: `tree-pass.h`.

## Integration Points
- Exports the EH APIs declared in `tree-eh.h`, so other optimization and lowering passes can query or maintain EH statement mappings and edge correctness.
- Interacts with language hooks for personality routines and with builtins such as `BUILT_IN_EH_POINTER`, `BUILT_IN_EH_COPY_VALUES`, `BUILT_IN_UNWIND_RESUME`, and target-specific cleanup failure functions.
- Coordinates closely with CFG maintenance, dominance information, unreachable block deletion, and SSA updating.

## Risks
- This file mutates both IR and CFG in many phases; stale EH mapping, stale dominance, or missed SSA updates would cause deep compiler miscompilations rather than obvious local failures.
- The logic for `try_finally` lowering is highly path-sensitive and must preserve escapes from gotos, returns, and exceptions simultaneously.
- Statement-to-region numbers use sign to encode `MUST_NOT_THROW`, so callers must preserve that convention exactly.
- Cleanup passes can delete handlers, landing pads, and personality routines; if reachability analysis is wrong, real EH behavior can be lost.
- Verification helpers are debug-oriented and not a substitute for full semantic testing; many failures would show up only under specific exception models or targets.

## Test/Build Signals
- Build signal: the multiple pass constructors in this file must match pass-pipeline registration elsewhere; compile success alone is not enough, but missing symbols here break large parts of the EH pipeline.
- Runtime signal: correct EH CFG edges, lowered `RESX`/`EH_DISPATCH` elimination, and preservation of language personality routines are key indicators that these passes executed correctly.
- Regression signal: GCC EH torture tests, language tests involving `try/catch/finally`, `-fnon-call-exceptions`, cleanup attributes, and sanitizer interaction are the natural coverage for this file.
