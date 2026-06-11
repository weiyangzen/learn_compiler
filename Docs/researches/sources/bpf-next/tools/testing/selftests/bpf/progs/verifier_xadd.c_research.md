# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_xadd.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_xadd.c`
- Purpose: tests atomic add (`BPF_ATOMIC`/xadd) alignment restrictions and register preservation.
- Key symbols: map/stack/pkt negative cases and `src_dst_got_mangled_*` positive cases ensuring source/destination regs survive repeated atomics.
- Dependencies/integration: uses map lookup, TC/XDP program types, and direct packet/stack accesses.
- Risks/study notes: compact ABI/JIT-relevant coverage for atomics; distinguishes access-class rejection (`pkt`) from alignment rejection (`stack`, `map`).
