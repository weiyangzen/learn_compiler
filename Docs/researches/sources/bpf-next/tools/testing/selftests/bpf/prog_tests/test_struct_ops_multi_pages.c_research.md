# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_multi_pages.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_multi_pages.c`
- Purpose: verifies that attaching a struct_ops map whose generated trampolines span more than one page succeeds.
- Key symbols: `do_struct_ops_multi_pages()`, `multi_pages` struct_ops map, and transient `bpf_link *link`.
- Execution path: open/load skeleton, attach struct_ops map, immediately destroy link and skeleton.
- Dependencies/integration: relies on BPF-side program volume/shape causing >1 page of trampoline code, noted in the comment.
- Risks/study notes: this is a pure load/attach smoke test; architecture sensitivity is acknowledged in the comment (“at least for x86”).
