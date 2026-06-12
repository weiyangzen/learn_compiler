# Research: sources/gcc/gcc/gimple-ssa-warn-access.cc

## Purpose
This translation unit implements GCC's `waccess` GIMPLE pass, a late SSA-aware warning pass focused on invalid memory accesses and related lifetime mistakes. Its scope goes beyond plain buffer bounds: it also diagnoses mismatched allocation/deallocation pairs, invalid pointer uses after deallocation or storage-end clobbers, misuse of string and atomic built-ins, non-string arguments passed to string APIs, and dangling-pointer flows that become visible after SSA and range information are available.

## Important APIs/data structures
- `pass_waccess`: the core `gimple_opt_pass` subclass. It owns pass-level state such as `pointer_query m_ptr_qry`, `hash_map<tree, gimple *> m_clobbers`, `bitmap m_bb_uids_set`, the current `function *m_func`, and flags controlling early vs dangling-pointer-only runs.
- Exported helpers declared in the paired header and defined here:
  - `check_nul_terminated_array(...)`
  - `warn_string_no_nul(...)`
  - `unterminated_array(...)`
  - `maybe_warn_nonstring_arg(...)`
  - `maybe_warn_for_bound(...)`
  - `check_access(...)`
- Specialized pass methods for builtin families:
  - `check_alloca`, `check_alloc_size_call`
  - `check_strcat`, `check_strncat`, `check_stxcpy`, `check_stxncpy`, `check_strncmp`
  - `check_memop_access`, `check_read_access`
  - `check_atomic_builtin`, `check_atomic_memmodel`, `maybe_warn_memmodel`
- Lifetime/dangling infrastructure:
  - `check_pointer_uses`
  - `gimple_call_return_arg`
  - `check_call_dangling`
  - `check_dangling_uses`
  - `check_dangling_stores`
  - `warn_invalid_pointer`
  - `use_after_inval_p`
- Static support tables around atomic diagnostics:
  - `memmodel_pair`
  - `memory_models[]`
  - `load_models[]`, `store_models[]`, `flag_clr_models[]`, `all_models[]`

## Control flow
`pass_waccess::execute(function *)` is the top-level driver. It computes dominator and post-dominator info, marks DFS back edges, enables ranger-backed range queries through `pointer_query`, resets statement UID tracking, then iterates every basic block through `check_block`.

`check_block` is the per-BB dispatcher. It walks non-debug statements and sends calls to `check_call`, all other statements to `check_stmt`.

`check_call` is the main decision hub:
- skips compiler-generated thunk calls and `IFN_ASAN_MARK`
- optionally runs dangling-pointer checking first; in the second dangling-only run it exits early after those checks
- routes built-in calls to `check_builtin`
- checks deallocation arguments for later invalid uses via `check_pointer_uses`
- runs generic access checking with `check_call_access`
- in non-early mode, follows with `maybe_check_dealloc_call` and `check_nonstring_args`

`check_builtin` fans out by built-in code into narrower handlers for allocation-size validation, string copy/concat families, raw memory operations, atomic built-ins, and read-only access checks. Those handlers commonly reduce the problem to `check_access`, `check_nul_terminated_array`, `maybe_warn_nonstring_arg`, or `maybe_warn_for_bound`.

`check_access` is the core bounds engine. It compares destination write sizes, source read limits, source string length, destination object size, and source object size under an `access_mode`, then emits warnings such as string overflow or overread when ranges prove a defect or a possible defect.

`check_stmt` handles non-call lifetime cases. It records storage-end clobbers in `m_clobbers`, clears clobber state when temporaries are revived by assignment, and diagnoses returns of pointers to locals when the clobber dominates the use.

After all BBs are visited, `execute` optionally runs whole-function dangling analysis:
- `check_dangling_uses()` scans SSA names, traces address-taken locals and pointer-returning flows through assignments, calls, and PHIs, then warns on uses after object lifetime end.
- `check_dangling_stores()` walks backward from function exits through predecessor blocks to find stores of local addresses into nonlocal locations that survive the function.

Finally the pass dumps pointer-query state when requested, flushes caches, disables ranger, clears pass-owned maps/bitmaps, and frees dominance info.

## Dependencies
- SSA/range infrastructure: `ssa.h`, `tree-ssa.h`, `gimple-range.h`, `pointer-query.h`
- GIMPLE traversal/manipulation: `gimple.h`, `gimple-iterator.h`, `gimple-fold.h`, `gimple-pretty-print.h`
- object-size and alias-related reasoning: `tree-object-size.h`, `tree-dfa.h`, `tree-cfg.h`, `cfganal.h`
- diagnostic plumbing: `diagnostic.h`, `diagnostic-core.h`, `diagnostic-context-rich-location.h`, `pretty-print-markup.h`, `gcc-urlifier.h`, `intl.h`
- builtin/function metadata: `builtins.h`, `calls.h`, `attr-fnspec.h`, `attribs.h`, `memmodel.h`
- language/target helpers: `langhooks.h`, `target.h`, `stringpool.h`, `demangle.h`
- integration with overlap diagnostics through `gimple-ssa-warn-restrict.h`

## Integration points
- Constructed by `make_pass_warn_access(gcc::context *)`, so pass-manager wiring elsewhere can instantiate it by name `"waccess"`.
- Exposes reusable helpers through `gimple-ssa-warn-access.h`; `gimple-ssa-warn-restrict.cc` includes this header and reuses shared access-warning logic.
- Depends on the function already being in CFG form (`PROP_cfg`) and benefits from SSA/ranger context for range precision.
- Shares warning behavior with command-line options such as `-Wfree-nonheap-object`, `-Wmismatched-alloc`, `-Wmismatched-new-delete`, `-Wdangling-pointer`, `-Wstringop-overflow`, and related string/alloc diagnostics.
- Uses dominance and post-dominance to decide whether an invalidation definitely precedes a use; that means its results are sensitive to CFG shape and prior optimization/inlining.

## Risks
- The file is large and combines several warning domains, so unintended interactions are a maintenance risk; changes to one checker can suppress or duplicate diagnostics in another.
- Precision depends heavily on `pointer_query` and ranger. Conservative range/object inference can degrade diagnostics into false negatives, while aggressive assumptions can create false positives.
- Dangling-pointer detection relies on CFG dominance and clobber bookkeeping; exceptional edges, revived temporaries, inlining artifacts, and unknown stores/calls are all subtle cases.
- Built-in-specific dispatch means new built-ins or changed function specs must be added deliberately or they will silently miss checks.
- Atomic memmodel validation is table-driven; mismatches between the tables and GCC's internal memory-model semantics would produce misleading diagnostics.

## Test/build signals
- `pass_data_waccess` names the pass `"waccess"` and assigns timer variable `TV_WARN_ACCESS`, which is the clearest build-time signal that this unit is a registered warning pass rather than a utility file.
- `gate()` currently enables the pass only when free/nonheap or mismatched allocation warnings are active; dangling and access-specific logic are controlled through pass parameters and downstream call paths, so build/regression tests need option coverage across multiple invocations of the pass.
- The file contains dump hooks via `dump_file` and `m_ptr_qry.dump(...)`, which are useful for compiler test baselines and debugging pass behavior.
- No standalone self-tests live here; validation necessarily comes from GCC testsuite cases that exercise specific warnings on GIMPLE/SSA-aware code patterns.
