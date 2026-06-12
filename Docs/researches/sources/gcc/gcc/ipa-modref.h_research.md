# Research: sources/gcc/gcc/ipa-modref.h

## Purpose

`ipa-modref.h` exposes the public summary contract for GCC's interprocedural mod/ref analysis. It defines the core `modref_summary` shape used by consumers, declares the query/finalization helpers implemented in `ipa-modref.cc`, and centralizes EAF-related constant masks used when interpreting call effects and parameter escape behavior.

Compared with the `.cc` file, this header is not an algorithmic implementation unit. Its main role is to define what other passes can read from mod/ref and how they should interpret common flag combinations.

## Important APIs/Data Structures

### Core typedefs

- `modref_records` is an alias for `modref_tree<alias_set_type>`. This is the main load/store tree representation used in non-LTO summaries.
- `eaf_flags_t` is an `unsigned short` holding escape-analysis flags.

### `modref_summary`

This is the main exported per-function summary structure. Key fields:

- `loads` and `stores`: transitive memory-access summaries.
- `kills`: store-kill records used by dead-store reasoning.
- `arg_flags`: per-parameter EAF facts.
- `retslot_flags` and `static_chain_flags`: EAF facts for synthetic parameter positions.
- one-bit status flags:
  - `writes_errno`
  - `side_effects`
  - `nondeterministic`
  - `calls_interposable`
  - `global_memory_read`
  - `global_memory_written`
  - `try_dse`
- `load_accesses`: post-finalization access count used for heuristics.

Member functions define the summary lifecycle:

- constructor/destructor
- `dump(FILE *) const`
- `useful_p(int ecf_flags, bool check_flags = true)`
- `finalize(tree)`

### Declared query/update APIs

- `get_modref_function_summary(cgraph_node *func)`
- `get_modref_function_summary(gcall *call, bool *interposed)`
- `ipa_modref_cc_finalize()`
- `ipa_merge_modref_summary_after_inlining(cgraph_edge *e)`
- `ipa_modref_callee_reads_no_memory_p(gcall *call)`

### Exported EAF masks

The header defines reusable composite masks:

- `implicit_const_eaf_flags`
- `implicit_pure_eaf_flags`
- `ignore_stores_eaf_flags`
- `implicit_retslot_eaf_flags`

It also defines the inline helper:

- `interposable_eaf_flags(int modref_flags, int flags)`

That helper weakens locally inferred EAF precision when a function may not bind to its current definition.

## Control Flow

This header does not implement a pass, but it establishes the expected control-flow stages for any consumer of mod/ref:

1. A pass requests a summary with one of the `get_modref_function_summary` overloads.
2. The summary may have been created locally, propagated interprocedurally, or reconstituted from LTO streams.
3. Consumers inspect `loads`, `stores`, flag bits, and `arg_flags` to answer specific optimization questions.
4. Lifecycle cleanup is coordinated through `ipa_modref_cc_finalize`.
5. Inlining-aware callers use `ipa_merge_modref_summary_after_inlining` so summaries remain valid after call graph rewrites.

The inline `interposable_eaf_flags` helper also encodes an important mini control flow: start from body-derived flags, then strip unsupported `NO_*_READ` facts and downgrade `EAF_UNUSED` into weaker guarantees when interposition means the actual body may differ.

## Dependencies

- The header assumes the presence of `modref_tree`, `alias_set_type`, `modref_access_node`, `tree`, `cgraph_node`, `cgraph_edge`, `gcall`, and the various `EAF_*` constants from other GCC headers.
- It is tightly coupled to `ipa-modref-tree.h` and `tree-core.h`-style EAF flag definitions even though those includes are expected to come from surrounding translation units.
- Consumers also depend on the semantics of `ECF_CONST` / `ECF_PURE` because `useful_p` and the implicit flag masks are interpreted relative to function call flags.

## Integration Points

- Alias analysis and memory-optimization passes consume `modref_summary` fields.
- IPA cloning/inlining infrastructure uses the declared merge/finalize hooks.
- Call-site optimizers use `ipa_modref_callee_reads_no_memory_p`.
- Any pass interpreting parameter escape behavior can reuse the exported implicit EAF masks instead of reconstructing them ad hoc.
- LTO readers/writers in `ipa-modref.cc` must stay layout-compatible with this structure definition.

## Risks

- `eaf_flags_t` is only `unsigned short`; the implementation relies on all tracked `EAF_*` bits fitting in that width. If new flags are added elsewhere without widening this type, truncation bugs are possible.
- `modref_summary` mixes raw pointers, `auto_vec`, and bitfields. Any consumer that assumes a field is initialized before `finalize` or before summary creation would be fragile.
- `interposable_eaf_flags` intentionally throws away some precise read facts. Consumers that ignore this downgrade path could mis-handle interposable or COMDAT-like functions.
- The header exports a transitive summary, not just local behavior. Misunderstanding that distinction would lead to wrong optimization assumptions around callees.

## Test/Build Signals

- Build compatibility depends on all translation units sharing the same definition of `modref_summary`, especially GTY-managed fields and `auto_vec` members.
- The inline helper and constant masks are compile-time integration points: breakage here would surface quickly as compile errors in mod/ref consumers.
- Useful validation signals include dump output from `modref_summary::dump`, successful inlining/clone updates, and tests that distinguish const/pure/interposable behavior at call sites.
