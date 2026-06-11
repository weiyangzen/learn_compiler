# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/prog_run_opts.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/prog_run_opts.c`
- Purpose: validates `bpf_prog_test_run_opts()` output sizing, errno handling, repeat accounting, and runtime stats integration.
- Key symbols/config: `check_run_cnt()` reads `bpf_prog_info.run_cnt`; first run intentionally uses too-small `data_out` buffer to expect `ENOSPC` while still getting full `data_size_out`, second run omits output and repeats twice.
- Dependencies/integration: `test_pkt_access.skel.h`, `bpf_enable_stats(BPF_STATS_RUN_TIME)`, `network_helpers.h`, `bpf_prog_get_info_by_fd()`.
- Risks/study notes: key nuance is that a test run can fail with `ENOSPC` yet still produce a meaningful retval and accurate required output size.
