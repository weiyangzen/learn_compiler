# Research: sources/gcc/gcc/gimple-warn-recursion.cc

## Purpose

`gimple-warn-recursion.cc` implements the `-Winfinite-recursion` GIMPLE pass. It detects functions whose control-flow graph has no path to the exit block that avoids a recursive self-call, and emits a primary warning plus per-callsite notes.

The analysis is intentionally lightweight and CFG-based. It does not attempt full proof of semantic nontermination; instead it looks for a syntactic/control-flow condition that strongly suggests unconditional infinite recursion, while carving out a few known escape mechanisms.

## Important APIs and data structures

- `const pass_data warn_recursion_data`
  Declares this as a `GIMPLE_PASS` named `"*infinite-recursion"` with required property `PROP_ssa`.
- `class pass_warn_recursion : public gimple_opt_pass`
  Encapsulates the pass state and execution logic.
- `bool gate (function *)`
  Enables the pass only when `warn_infinite_recursion` is active.
- `unsigned int execute (function *func)`
  Pass entry point. Initializes analysis state, runs the search from the entry block, and emits diagnostics if no escape path exists.
- `bool find_function_exit (basic_block bb_start)`
  Core graph walk. Returns true if it finds any path from the starting block to `EXIT_BLOCK_PTR_FOR_FN (m_func)` without hitting a recursive self-call first.
- `vec<gimple *> *m_calls`
  Stores recursive call statements encountered on the failing search.
- `bitmap m_visited`
  Tracks visited basic blocks to prevent revisiting during the worklist traversal.
- `function *m_func`, `built_in_function m_built_in`, `bool noreturn_p`
  Cached function-level facts used to refine call classification.

## Control flow

`execute` sets up temporary storage (`auto_bitmap visited`, `auto_vec<gimple *> calls`), caches function attributes, identifies whether the current function is itself a builtin replacement, and starts the search from `ENTRY_BLOCK_PTR_FOR_FN`.

`find_function_exit` performs a worklist traversal over CFG successors:

1. Pop a basic block, skip it if already visited.
2. If it is the function exit block, return `true`.
3. Scan non-debug statements in the block.
4. For each call:
   - Treat `__builtin_longjmp`, `__cxa_throw*`, and `siglongjmp` as recursion-breaking exits.
   - If analyzing a builtin definition that calls the same builtin code, record it as recursive unless it is the permitted `gnu_inline extern inline` case.
   - If the enclosing function is `noreturn`, treat any `ECF_NORETURN` call as an escape.
   - If the callee declaration equals `m_func->decl`, record the statement as recursive and stop exploring successors from this block.
5. If the block had no disqualifying recursive call, push unvisited successors.

If the search never reaches the exit block and `m_calls` is non-empty, `execute` emits:

- `warning_at (DECL_SOURCE_LOCATION (func->decl), OPT_Winfinite_recursion, "infinite recursion detected")`
- `inform` notes for each stored recursive callsite that has a known location.

The pass always returns `0`, indicating analysis-only behavior with no TODO flags.

## Dependencies

- Pass framework: `tree-pass.h`, `gimple_opt_pass`, `pass_data`
- GIMPLE/SSA/CFG infrastructure: `gimple.h`, `ssa.h`, `gimple-iterator.h`
- Diagnostics: `diagnostic-core.h`
- Attribute queries: `attribs.h`
- CFG helpers and macros such as `ENTRY_BLOCK_PTR_FOR_FN`, `EXIT_BLOCK_PTR_FOR_FN`, `FOR_EACH_EDGE`
- Call inspection helpers: `is_gimple_call`, `gimple_call_fndecl`, `gimple_call_builtin_p`, `gimple_call_flags`

The file depends on existing SSA/CFG construction. It does not build CFG facts itself.

## Integration points

- Constructed via `make_pass_warn_recursion (gcc::context *ctxt)`, which returns a new `pass_warn_recursion`.
- Runs in the GCC pass pipeline as a GIMPLE pass requiring SSA.
- Reuses generic call classification from `gimple.cc`/`gimple.h` such as builtin detection and call flags.
- Feeds into GCC’s diagnostics pipeline through `warning_at` and `inform`.

## Risks

- The analysis is path-based but shallow: it stops successor exploration once a block contains a recursive call, so precision depends on the assumption that such a call unconditionally blocks reaching an exit on that path.
- Escape detection is partly name-based for throw/`siglongjmp`, which is pragmatic but brittle if conventions change.
- The builtin self-call special case is subtle and could under- or over-warn if inline/external builtin replacement semantics change.
- Because the pass runs on SSA GIMPLE but uses a relatively simple CFG search, it may miss more complex mutually recursive or conditionally terminating cases by design.

## Test/build signals

- No selftests are defined in this file.
- Strong build signals come from pass registration and virtual override correctness; API drift in `gimple_opt_pass`, CFG iterators, or call helpers would fail compilation.
- Runtime validation is primarily diagnostic regression testing elsewhere in GCC’s testsuite, especially warning tests for `-Winfinite-recursion`.
- The use of `auto_bitmap`, `auto_vec`, and exact call helpers suggests low resource-management risk in normal builds.
