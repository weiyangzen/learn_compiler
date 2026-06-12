# Research: sources/gcc/gcc/symtab-clones.cc

## Purpose
`symtab-clones.cc` instantiates the symbol-summary storage for `clone_info` objects. It is intentionally small: the file exists to allocate the per-node summary lazily and configure hook behavior appropriate for virtual clone metadata.

## Important APIs/data structures
- Anonymous `clone_infos_t` subclass of `function_summary<clone_info *>`.
- `clone_info::get_create(cgraph_node *)`: the only nontrivial implementation in the file.
- Global storage endpoint `symtab->m_clones`, which holds the summary object for all clone metadata.

## Control flow
- `clone_info::get_create` is the whole execution path:
- If `symtab->m_clones` is absent, it allocates a GC-backed `function_summary<clone_info *>`.
- It immediately disables insertion and duplication hooks, meaning clone metadata is created only on explicit demand and is not automatically copied when nodes are inserted or duplicated.
- It then returns `get_create(node)` from the summary store, allocating the node's `clone_info` if needed.
- The anonymous subclass adds no custom behavior, which reinforces that clone metadata is purely caller-driven.

## Dependencies
- Includes core GCC callgraph/symbol-table infrastructure plus `symbol-summary.h`, `symtab-clones.h`, and LTO/data-streamer headers.
- Uses GGC allocation via `ggc_alloc_no_dtor`.
- Depends on the global `symtab` instance exposing `m_clones`.

## Integration points
- IPA passes that need clone metadata call `clone_info::get_create`, not the summary type directly.
- By disabling automatic hooks, the file makes a clear integration contract: passes performing clone duplication must copy or rebuild `clone_info` explicitly if needed.
- LTO includes suggest the metadata participates in a broader cloning/LTO ecosystem even though this file does not itself stream data.

## Risks
- Disabling duplication hooks is a deliberate policy choice. Any pass assuming clone metadata propagates automatically across node duplication will lose information.
- The implementation allocates a generic `function_summary<clone_info *>` rather than the local subclass type; that is sufficient here because no overrides are needed, but it means future custom behavior must update this constructor.
- The file offers no validation of `tree_map` or `param_adjustments`; malformed payloads are possible if producers misuse the API.

## Test/build signals
- Minimal logic means regressions are mainly visible through IPA clone users rather than direct file-local behavior.
- Successful GC allocation and symbol-table cleanup are implicit build signals.
- Tests that duplicate callgraph nodes without explicit clone-info copying are useful to confirm the intended "no automatic duplication" policy.
