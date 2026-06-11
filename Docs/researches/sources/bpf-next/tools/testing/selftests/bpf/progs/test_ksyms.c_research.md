# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_ksyms.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_ksyms.c`
Basic ksym selftest for typed and typeless symbol address resolution, including weak missing symbols. Important globals store addresses/sizes for `bpf_link_fops`, `__start_BTF`/`__stop_BTF`, `__per_cpu_start`, and weak `bpf_link_fops1`. Its role is verifying `__ksym` relocation and default-zero weak behavior.
