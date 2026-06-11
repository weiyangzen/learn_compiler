# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_btf_ext.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_btf_ext.c`
- Purpose: checks that libbpf-exposed line info and func info match the kernel-reported `bpf_prog_info` BTF ext records for a loaded program.
- Important symbols: `subtest_line_func_info()`, `bpf_prog_get_info_by_fd()`, `bpf_program__line_info()`, `bpf_program__func_info()`, count checks against `bpf_program__line_info_cnt()` / `func_info_cnt()`, then `ASSERT_MEMEQ`.
- Dependencies: `test_btf_ext.skel.h`, `btf_helpers.h`, `struct bpf_line_info`, `struct bpf_func_info`.
- Integration role: consistency test between libbpf’s parsed BTF ext metadata and the kernel ABI returned from `BPF_OBJ_GET_INFO_BY_FD`.
- Risks: sensitive to record sizing/count semantics and BTF ext generation details; only one program (`global_func`) is sampled.
- Study notes: this is a pure metadata ABI test, useful when debugging disagreements between skeleton-side symbol/source mapping and kernel-reported line/function info.
