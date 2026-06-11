# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_flavors.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_flavors.c`
This verifies CO-RE “flavor” matching across alternate local layouts for the same target type. The important symbols are `core_reloc_flavors___reversed`, `core_reloc_flavors___weird`, and the `CORE_READ` macro wrapping `bpf_core_read()`. Integration-wise it proves field accessors can survive reordered and overlapping local declarations; the main study point is that local type layout is intentionally wrong, so success depends entirely on BTF/CO-RE flavor resolution.
