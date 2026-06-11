# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/iters_looping.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_looping.c`
Purpose: smaller asm-heavy tests for numeric iterator loops. It includes a BTF-emission workaround (`force_clang_to_emit_btf_for_externs`), then covers first-element consumption, missing NULL checks, wrong-sized reads, simple accumulation loops, and a widening-stack-size regression via a subprog whose stack depth changes by branch. Study note: this file is narrower than `iters.c`; it is mostly about low-level verifier behavior for iterator loops emitted from inline asm.
