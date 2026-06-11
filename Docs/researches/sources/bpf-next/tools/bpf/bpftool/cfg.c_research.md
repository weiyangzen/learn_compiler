# Research: sources/bpf-next/tools/bpf/bpftool/cfg.c

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bpf/bpftool/cfg.c`
- Purpose: constructs and prints a DOT-format control-flow graph for translated eBPF programs.
- Important symbols/data structures: `struct cfg` owns function list; `struct func_node` partitions pseudo-call subprograms; `struct bb_node` models basic blocks; `struct edge_node` models fallthrough/jump relationships.
- Important algorithms: `cfg_partition_funcs()` splits the instruction stream on `BPF_PSEUDO_CALL` targets; `func_partition_bb_head()/tail()` identify block boundaries from jump targets and successors; `func_add_special_bb()` inserts ENTRY/EXIT dummies; `cfg_dump()` emits Graphviz subgraphs per function and uses `dump_xlated_for_graph()` for instruction labels.
- Dependencies: Linux list macros, BPF instruction encoding helpers, and `xlated_dumper` formatting routines.
- Integration role: backs bpftool CFG visualization for inspected xlated programs.
- Risks/study notes: CFG construction is purely structural and assumes verifier-accepted instruction streams; memory allocation failures abort graph build silently apart from `p_err`; no cross-function call edges are emitted beyond subgraph partitioning.
