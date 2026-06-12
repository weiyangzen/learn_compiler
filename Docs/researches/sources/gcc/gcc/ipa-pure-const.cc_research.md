# Research: sources/gcc/gcc/ipa-pure-const.cc

## Purpose
This file implements GCC’s analysis and propagation for function effect attributes such as `const`, `pure`, `nothrow`, and `malloc`, plus related warning passes that suggest user annotations. It combines local body inspection, callgraph propagation, LTO summary transport, and declaration updates.

## Important APIs/Data Structures
- Core lattices:
  - `enum pure_const_state_e`: `IPA_CONST`, `IPA_PURE`, `IPA_NEITHER`.
  - `enum malloc_state_e`: `STATE_MALLOC_TOP`, `STATE_MALLOC`, `STATE_MALLOC_BOTTOM`.
- Per-function state:
  - `class funct_state_d`: tracks `pure_const_state`, previously known flags, `looping`, `can_throw`, `can_free`, and `malloc_state`.
  - `funct_state_summary_t`: summary table keyed by `cgraph_node`.
- Main analysis helpers:
  - `analyze_function()`
  - `check_decl()`
  - `check_op()`
  - `check_call()`
  - `state_from_flags()`
  - `better_state()` / `worse_state()`
  - `builtin_safe_for_const_function_p()`
- IPA propagation stages:
  - `propagate_nothrow()`
  - `propagate_malloc()`
  - `propagate_pure_const()`
- Public and pass-facing entrypoints:
  - `ipa_make_function_const()`
  - `ipa_make_function_pure()`
  - `make_pass_ipa_pure_const()`
  - local GIMPLE passes also defined in this file, including `pass_local_pure_const`, `pass_warn_function_noreturn`, and `pass_nothrow`.
- LTO hooks:
  - `pure_const_generate_summary()`
  - `pure_const_write_summary()`
  - `pure_const_read_summary()`

## Control Flow
1. Local inspection starts in `analyze_function()`. It initializes a pessimism-to-precision lattice at `IPA_CONST`, reads any preexisting flags from `flags_from_decl_or_type()`, and scans every basic block and GIMPLE statement.
2. Statement-level helpers degrade the state when the function:
   - touches volatile memory,
   - reads non-readonly global/static memory,
   - writes global/static memory,
   - performs unsafe indirect memory accesses,
   - calls unknown, external, indirect, or effectful callees,
   - can throw or can free memory.
3. In IPA mode, direct static/global loads and stores are not fully classified locally; later propagation consumes `ipa_ref` edges instead.
4. `pure_const_generate_summary()` runs local analysis across defined functions and stores `funct_state_d` summaries. Clones created later reuse these summaries via `funct_state_summary_t::duplicate()`.
5. `pass_ipa_pure_const::execute()` runs three propagation stages in order:
   - `propagate_nothrow()`: finds SCCs and marks declarations `TREE_NOTHROW` when no path can throw externally.
   - `propagate_malloc()`: iterates to a fixpoint over return-callee relationships and sets `DECL_IS_MALLOC` when safe.
   - `propagate_pure_const()`: walks reduced postorder SCCs, merges local function state, callees, indirect-call ECF flags, and `ipa_ref` load/store edges, then updates declarations to `const` or `pure`.
6. Propagation respects GCC’s availability model. Interposable targets, indirect calls, recursion, and unresolved binding can force more conservative states, including downgrading an apparent `const` call to `pure`.
7. The pass may return `TODO_remove_functions` if newly assigned attributes make constructor/destructor cleanup possible.
8. LTO support serializes compact bit-packed summaries in `LTO_section_ipa_pure_const` and reconstructs them during LTRANS.
9. The same source file also defines local non-IPA passes that reuse the analysis logic for early per-function flag setting and warning emission.

## Dependencies
- This file depends on a wide spread of GCC middle-end infrastructure: GIMPLE, CFG, exception analysis, loop reasoning, scalar evolution, callgraph summaries, IPA propagation summaries, diagnostics, and LTO streaming.
- `ipa_ref` and callgraph edge metadata are key integration dependencies during propagation.
- It uses `ipa_call_summaries` for the malloc analysis and `symtab-thunks.h` for thunk handling.
- Warning helpers rely on target and language hooks such as `targetm.warn_func_return()` and `lang_hooks`.

## Integration Points
- The pass writes directly back to function declarations via `set_const_flag`, `set_pure_flag`, `set_nothrow_flag`, and `set_malloc_flag`.
- Many later optimization decisions consume these flags rather than re-deriving effect information.
- LTO partitions exchange the summaries produced here, so the pass participates in whole-program effect propagation.
- Warning-oriented passes in the same file bridge optimization knowledge into user-facing diagnostics like `-Wsuggest-attribute=const`, `pure`, `malloc`, `noreturn`, `cold`, and `returns_nonnull`.

## Risks
- The logic is intentionally conservative, but the edge cases are dense: recursion, non-call exceptions, interposition, thunks, builtins, and “cannot return” paths all interact.
- The lattice merge rules are asymmetric: `better_state()` respects previously known user annotations while `worse_state()` enforces pessimism for propagation; bugs here would silently overstate or understate purity.
- IPA and local modes intentionally treat memory references differently. If `ipa_ref` construction and local scanning diverge, the resulting classification could be inconsistent.
- `propagate_malloc()` explicitly notes missing indirect-call support, so the malloc result is knowingly incomplete in some programs.
- Declaration updates are suppressed for inline clones sharing the same decl, which avoids one class of bugs but means state and declaration can temporarily diverge across clones.

## Test/Build Signals
- The file contains extensive dump instrumentation, named lattices, and warning paths, which suggests it is exercised both by optimization regression tests and diagnostics tests.
- It registers multiple passes, not just one IPA pass, so failures can surface in both early local optimization and whole-program IPA/LTO pipelines.
- LTO serialization uses explicit bit-packing and section names, indicating dedicated cross-stage compatibility is part of the expected test surface.
- The pass returns standard TODO flags and consults `dbg_cnt (ipa_attr)`, which is a signal that developers expect to gate and inspect attribute assignment during debugging and bootstrap testing.
