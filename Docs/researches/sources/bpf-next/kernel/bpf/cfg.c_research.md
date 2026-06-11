# Research: sources/bpf-next/kernel/bpf/cfg.c

Source group: `group-003901-5f14c9575b43`
Grouped report: `Docs/researches/groups/group-003901-5f14c9575b43_research.md`

## `sources/bpf-next/kernel/bpf/cfg.c`
- Purpose: verifier-side control-flow graph construction and analysis for BPF programs. It validates reachability/loop constraints in `bpf_check_cfg()`, computes postorder for later dataflow in `bpf_compute_postorder()`, and computes SCCs with a non-recursive Tarjan variant in `bpf_compute_scc()`.
- Important symbols: DFS state flags `DISCOVERED`/`EXPLORED`; `push_insn()` labels fallthrough/branch edges and rejects out-of-range jumps or back-edges for non-`bpf_capable` callers; `visit_insn()` models calls, helper/kfunc side effects, `BPF_JA`, indirect goto/jump tables, abnormal returns, and callback-related prune/checkpoint marks.
- Jump-table handling: `bpf_iarray_realloc()`, `bpf_copy_insn_array_uniq()`, `jt_from_map()`, `jt_from_subprog()`, and `create_jt()` build deduplicated indirect-jump targets from BPF maps and ensure every target stays within the containing subprogram.
- Integration role: populates verifier CFG metadata in `env->cfg`, sets pruning/jump points through external verifier helpers, and propagates per-subprog effects (`changes_pkt_data`, `might_sleep`) up the call graph via `merge_callee_effects()`. Final top-level marks are copied into `env->prog->aux`.
- Risks/study notes: correctness depends on DFS ordering and non-recursive-call assumptions when merging callee effects; indirect-jump safety depends on map contents and subprog bounds checks; `ldimm64` is specially protected against jumps into its second half; exception callback subprograms are explored in a second pass if present.
