# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/legacy_printk.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/legacy_printk.c`
Purpose: compares legacy printk plumbing via explicit maps against modern global-variable-based plumbing, with the modern variant allowed to fail on older kernels. Important symbols are `execute_one_variant(bool legacy)`, selective autoload of `handle_legacy` vs `handle_modern`, and result retrieval from either maps or BSS variables. Dependencies: `test_legacy_printk.skel.h` and a tracepoint-triggered `usleep(1)`. Risks/study notes: this is a compatibility test; only the legacy path is strictly required to pass.
