# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/clone_attach_btf_id.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/clone_attach_btf_id.c`
- Purpose: checks that `bpf_program__clone()` honors caller-provided `attach_btf_id` overrides. It prepares one skeleton object, clones once with default resolution from section name and once with explicit `bpf_prog_load_opts.attach_btf_id`, then confirms via `bpf_prog_get_info_by_fd()`.
- Dependencies/integration: depends on `clone_attach_btf_id.skel.h` and `libbpf_find_vmlinux_btf_id()` lookups for `bpf_fentry_test1/2`. Risks/study notes: narrowly focused on libbpf clone/load semantics; relies on target functions existing in kernel BTF.
