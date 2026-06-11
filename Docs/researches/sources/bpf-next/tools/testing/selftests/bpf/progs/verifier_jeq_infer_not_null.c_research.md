# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_jeq_infer_not_null.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_jeq_infer_not_null.c`
Tests nullability refinement from pointer-equality branches, especially that `JEQ/JNE` can turn `PTR_TO_SOCKET_OR_NULL` or `PTR_TO_MAP_VALUE_OR_NULL` into non-null pointers on the correct branch only. Important symbols are `map_xskmap` and the naked assembly programs using `bpf_sk_fullsock()` and `bpf_map_lookup_elem()` with explicit `r0/r7` comparisons plus log-message assertions. It integrates as a focused verifier dataflow test; study the branch polarity carefully because paired tests intentionally prove both the positive inference path and the forbidden branch that must remain nullable.
