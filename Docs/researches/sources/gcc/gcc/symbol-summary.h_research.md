# Research: sources/gcc/gcc/symbol-summary.h

## Purpose
`symbol-summary.h` provides generic summary containers that attach pass-specific metadata to callgraph nodes and edges. It abstracts lifecycle handling around symbol-table insertion, removal, and duplication hooks so IPA and middle-end passes can associate auxiliary state with functions or calls without managing hook plumbing manually.

## Important APIs/data structures
- `function_summary_base<T>`: common base for node summaries. It stores the owning `symbol_table`, hook callbacks, hook registrations, and an `object_allocator<T>`.
- `function_summary<T *>`: hash-map-backed summary store keyed by `cgraph_node` UID.
- `fast_function_summary<T *, V>`: vector-backed node summary keyed by `summary_id` for faster indexed access; storage flavor is selected by `V` (`va_heap` or `va_gc`).
- `call_summary_base<T>`, `call_summary<T *>`, and `fast_call_summary<T *, V>` provide the same patterns for `cgraph_edge` summaries.
- Lifecycle methods: `get_create`, `get`, `remove`, `exists`, `traverse`, `enable_*_hook`, `disable_*_hook`, and `unregister_hooks`.
- Hook entry points: `symtab_insertion`, `symtab_removal`, and `symtab_duplication` for nodes; removal and duplication counterparts for edges.
- `m_initialize_when_cloning` in call summaries allows duplication to create source summaries on demand during edge cloning.

## Control flow
- Construction registers the relevant symbol-table hooks immediately. Node summaries add insertion, removal, and duplication hooks; call summaries add removal and duplication hooks.
- Default virtual operations enforce intended use. `insert` and `duplicate` in base classes call `gcc_unreachable` so subclasses must override behavior when hook-driven initialization or copy is required.
- `get_create` is the main access path for passes. It lazily allocates an item using either GGC or an object allocator, then stores it in the backing map/vector.
- On symbol removal hooks, the summary removes the entry and releases the owned object.
- On duplication hooks, the summary fetches the original item and either copies into a newly created destination item or skips duplication when no source summary exists.
- Destructors unregister hooks first, then iterate over all stored summaries and release each item.
- GC support is specialized with `gt_ggc_mx` / `gt_pch_nx` friends so the collector can mark vector/map storage when `va_gc` or `m_ggc` is in use.

## Dependencies
- Depends on GCC callgraph and symbol-table types: `symbol_table`, `cgraph_node`, `cgraph_edge`, and hook-list types.
- Uses GCC containers and allocators: `hash_map`, `vec`, `object_allocator`, `int_hash`, and GGC allocation helpers.
- Relies on GCC's GC/PCH marking interfaces via `GTY`, `gt_ggc_mx`, and `gt_pch_nx`.

## Integration points
- Used by specific summary owners such as thunk and clone metadata in `symtab-thunks.cc` and `symtab-clones.cc`.
- Intended for IPA passes that need per-function or per-call data surviving symbol-table mutations and cloning.
- The separation between hash-backed and vector-backed variants lets callers trade memory/layout characteristics against lookup speed depending on pass behavior.

## Risks
- Hook registration is automatic, so misuse of overrides can cause summary objects to be created or duplicated at unexpected times.
- The default base-class virtuals intentionally crash via `gcc_unreachable`; a subclass that forgets an override will fail only when the relevant hook fires.
- Lifetime is delicate around cloning and removal. Passes that keep raw pointers into summary payloads after a symbol-table event can dangle.
- The templates assume pointer payloads only; type misuse is prevented through incomplete primary templates, but error messages may be non-obvious.

## Test/build signals
- There are no standalone tests or assertions beyond `gcc_checking_assert` and `gcc_unreachable`, so correctness is mainly exercised indirectly through passes that instantiate these templates.
- The explicit hook-oriented design means cloning/removal-heavy IPA and LTO testcases are the main behavioral signal for regressions.
- GC-specialized helpers indicate this header participates in GCC's generated GTY infrastructure and must remain compatible with collector expectations.
