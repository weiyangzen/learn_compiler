# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_branches.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_branches.c`
- Purpose: validates `bpf_read_branch_records()` through perf-event attached BPF, with both correctly configured hardware branch sampling and a negative software-event case.
- Key symbols/config: `check_good_sample()`, `check_bad_sample()`, `test_perf_branches_common()`, `test_perf_branches_hw()`, `test_perf_branches_no_hw()`; `perf_event_attr` uses `PERF_SAMPLE_BRANCH_STACK`, `PERF_SAMPLE_BRANCH_USER | PERF_SAMPLE_BRANCH_ANY`, pins execution to CPU 0, and waits for `skel->bss->run_cnt`.
- Dependencies/integration: `test_perf_branches.skel.h`, libbpf perf attach APIs, selftest `CHECK/ASSERT` helpers; integrates with perf infrastructure and BPF skeleton BSS outputs (`written_*`, `required_size_out`, `valid`).
- Risks/study notes: content correctness of branch entries is intentionally not decoded; test mostly checks sizes/error codes and skips on unsupported PMU/LBR setups (`ENOENT`, `EOPNOTSUPP`, `EINVAL`).
