# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_autosize.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_autosize.c`
- Purpose: synthesizes a custom “kernel BTF” with 32-bit pointer size, loads `test_core_autosize` against it, and validates CO-RE autosizing/downsizing/probed field access through `.bss` output; then reloads with `handle_signed` enabled and expects load failure.
- Dependencies/integration: uses low-level `btf__add_*` APIs, temporary BTF file emission, direct `.bss` map lookup, and `test_core_autosize.skel.h`. Risks/study notes: tightly coupled to exact test struct layout and expected constants; useful for studying user-space construction of synthetic BTF inputs for CO-RE tests.
