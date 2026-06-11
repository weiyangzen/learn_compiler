# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_nesting.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_nesting.c`
Focused CO-RE test for nested anonymous union/struct access chains like `a.a.a` and `b.b.b`. Important symbols are `core_reloc_nesting`, its nested subtypes, and two `CORE_READ()` calls into the mirrored output buffer. Its role is to ensure access-string generation handles repeated member names correctly; the risk is mainly verifier/path fragility if nesting rules change.
