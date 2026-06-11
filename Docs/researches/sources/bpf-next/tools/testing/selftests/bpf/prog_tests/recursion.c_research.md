# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/recursion.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/recursion.c`
- Purpose: checks recursion protection/accounting for map-triggered BPF execution.
- Key symbols/config: attaches `recursion`, deletes from `hash1` and `hash2` twice each to drive `pass1`/`pass2` counters, then reads `bpf_prog_info.recursion_misses` from program `on_delete` and expects `2`.
- Dependencies/integration: `recursion.skel.h`, map delete side effects, program info query.
- Risks/study notes: concise but useful for understanding how the kernel records prevented recursive invocations separately from successful passes.
