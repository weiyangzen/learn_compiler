# Research: sources/gcc/gcc/ddg.cc

## Purpose
`ddg.cc` builds and analyzes GCC's RTL Data Dependence Graph (DDG) for single-basic-block loops, primarily to support modulo scheduling and related instruction scheduling analyses. It derives register and memory dependences, tracks cross-iteration backarcs, and computes strongly connected components with recurrence lengths.

## Important APIs/data structures
- Graph constructors/destructors: `create_ddg`, `free_ddg`, `create_ddg_all_sccs`, `free_ddg_all_sccs`.
- Query/dump helpers: `get_node_of_insn`, `find_successors`, `find_predecessors`, `find_nodes_on_paths`, `print_ddg`, `vcg_print_ddg`, `print_sccs`.
- Internal dependency builders: `build_intra_loop_deps`, `build_inter_loop_deps`, `add_cross_iteration_register_deps`, `add_intra_loop_mem_dep`, `add_inter_loop_mem_dep`.
- Structural types come from `ddg.h`: `ddg`, `ddg_node`, `ddg_edge`, `ddg_scc`, `ddg_all_sccs`.

## Control flow
`create_ddg` scans one basic block, counts nondebug instructions, allocates nodes in instruction order, identifies the closing branch, and initializes per-node predecessor/successor bitmaps plus `max_dist` arrays. It then calls:
- `build_intra_loop_deps`, which uses scheduler dependency analysis (`sched_analyze`) to import register dependencies and supplements them with explicit memory-dependence edges.
- `build_inter_loop_deps`, which consults DF reaching-def information to create cross-iteration true/output/anti edges and memory backarcs.

Dependency creation is split between `create_ddg_dep_from_intra_loop_link` for scheduler-provided deps and `create_ddg_dep_no_link` for synthetic edges. Both compute latency and encode dependence kind/data type. Special logic suppresses some register anti-deps when modulo scheduling with regmoves is enabled, except in cases like CCmode defs, branch uses, or autoincrement addresses where breaking the edge would be unsafe.

SCC analysis starts from backarcs in `create_ddg_all_sccs`. It forms SCC node sets by intersecting nodes reachable from backarc destinations with nodes that can reach the sources, marks SCC membership, computes longest zero-distance paths with a Floyd-Warshall-like pass over `max_dist`, and derives recurrence length as the maximum latency/distance ratio across SCC backarcs. Results are sorted in descending recurrence order.

## Dependencies
- Requires `df.h` for reaching-def and def/use traversal.
- Relies on scheduler interfaces from `insn-attr.h` and `sched-int.h`.
- Uses RTL inspection helpers from `rtl.h` and `rtl-iter.h`.
- Entire implementation is guarded by `#ifdef INSN_SCHEDULING`.

## Integration points
- Consumed by scheduling passes that need loop dependence information, especially modulo scheduling.
- Uses DF RD information for cross-iteration register dependencies and alias analysis (`may_alias_p`) for memory edges.
- VCG and textual dump routines plug into GCC debugging workflows.

## Risks
- The implementation assumes a single-basic-block loop and asserts the presence of a closing branch; misuse on other CFG shapes would fail.
- SCC recurrence analysis currently assumes cycles contain a single backarc, noted directly in the code as a simplifying assumption.
- Memory-dependence handling is conservative and can explode edge counts, especially when `flag_modulo_sched_allow_regmoves` forces extra intra-memory edges.
- `get_node_of_insn` is linear in node count and is called repeatedly, so very large blocks pay extra lookup cost.

## Test/build signals
- Assertions validate structural invariants such as unique SCC membership, branch presence, and RD consistency.
- Dump helpers (`print_ddg`, `vcg_print_ddg`, `print_sccs`) provide manual inspection signals.
- No local unit tests exist; confidence comes from scheduler regression tests and checking-enabled builds.
