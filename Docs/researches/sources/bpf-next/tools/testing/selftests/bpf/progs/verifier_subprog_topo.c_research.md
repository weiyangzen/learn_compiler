# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_subprog_topo.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_subprog_topo.c`
- Purpose: checks verifier subprogram topological ordering for linear, diamond, mixed static/global, shared-leaf, duplicate-call, callback, and no-call graphs.
- Key symbols: small call graph fragments (`linear_a/b`, `diamond_a/b/c`, `global_a/b`, `loop_cb`, `loop_cb2`); each entry program asserts `topo_order[...] = ...` messages.
- Dependencies/integration: uses `bpf_loop` for callback inclusion in topology and `bpf_misc.h` log assertions; mixes naked asm subprogs with normal C callbacks.
- Risks/study notes: expected order is partly structural and partly implementation-defined, so this file is sensitive to verifier graph-walk changes; good reference for how callback bodies participate in verifier subprog ordering.
