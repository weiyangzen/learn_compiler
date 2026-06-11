# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ksyms_btf.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ksyms_btf.c`
Purpose: broader BTF-backed ksym tests covering typed/per-CPU access, null-check enforcement, weak symbol handling, light skeleton parity, and rejection of writes to ksym memory. Important symbols are `test_basic()`, `test_null_check()`, `test_weak_syms()`, `test_write_check()`, and the initial guard for kernel BTF containing `.data..percpu`. Dependencies: multiple skeletons plus libbpf BTF parsing APIs. Risks/study notes: several subtests are verifier/load negatives, and weak-symbol behavior is encoded as zero/nonzero outputs rather than attachment failures.
