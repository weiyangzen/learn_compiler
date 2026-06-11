# Research: sources/bpf-next/tools/testing/selftests/bpf/Makefile

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/Makefile`
- Purpose/role: large build/orchestration file for BPF selftests, including host/target libbpf/bpftool builds, kernel modules, BPF object compilation, skeleton generation, docs, and multi-flavor test runners.
- Key symbols/deps/risks: key build axes include `TEST_GEN_PROGS`, `TEST_GEN_PROGS_EXTENDED`, `TEST_KMODS`, `BPFOBJ`, `DEFAULT_BPFTOOL`, `VMLINUX_BTF`, and the `DEFINE_TEST_RUNNER`/`DEFINE_TEST_RUNNER_RULES` macros that generate runner-specific build graphs. Study note: this file is central infrastructure and encodes many ABI/toolchain assumptions, especially around Clang/BPF, BTF availability, and cross-compilation.
