# Research: sources/bpftool/src/cfg.c

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/src/cfg.c`
- Purpose: builds and dumps a control-flow graph for eBPF instruction streams as Graphviz DOT.
- Important symbols/functions: internal structs `cfg`, `func_node`, `bb_node`, `edge_node`; phases `cfg_partition_funcs`, `func_partition_bb_head/tail`, `func_add_special_bb`, `func_add_bb_edges`, `cfg_build`, `cfg_dump`, exported `dump_xlated_cfg`.
- Dependencies: Linux intrusive lists (`<linux/list.h>`), BPF instruction encoding macros from mirrored UAPI headers, `xlated_dumper.h` for `dump_xlated_for_graph`, and logging via `main.h`.
- Integration role: analyzes already-decoded instruction buffers and splits them first into subprograms/functions using pseudo-calls, then into basic blocks using jumps, then emits DOT with ENTRY/EXIT synthetic blocks.
- Risks: CFG discovery assumes kernel-style BPF instruction semantics and uses raw pointer arithmetic over instruction arrays. It distinguishes `BPF_CALL`, `BPF_EXIT`, `BPF_JA`, conditional jumps, and fallthrough; unexpected opcodes or malformed offsets would break graph correctness. Error handling is mostly OOM-or-bail.
- Study notes: there is no explicit verifier-style validation here; it assumes the input program is already valid enough for structural partitioning. The hidden/invisible ENTRY→EXIT edge is purely for nicer graph layout.
