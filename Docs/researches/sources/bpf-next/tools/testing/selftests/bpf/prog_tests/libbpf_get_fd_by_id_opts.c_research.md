# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/libbpf_get_fd_by_id_opts.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/libbpf_get_fd_by_id_opts.c`
Purpose: validates `*_get_fd_by_id_opts` behavior, especially readonly map FD reopening and the absence of kernel support for prog/link/BTF opts. Important symbols are `fd_opts_rdonly`, `bpf_map_get_info_by_fd()`, `bpf_map_get_fd_by_id_opts()`, and expected `-EINVAL` from `bpf_prog_get_fd_by_id_opts()`, `bpf_link_get_fd_by_id_opts()`, and `bpf_btf_get_fd_by_id_opts()`. Dependencies: `test_libbpf_get_fd_by_id_opts.skel.h` and libbpf ID-based reopen APIs. Risks/study notes: this is an ABI contract test around open flags and read-only semantics.
