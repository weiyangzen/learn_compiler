# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_link.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_link.c`
- Purpose: tests `BPF_LINK_TYPE_PERF_EVENT` lifecycle, info lookup, and detach-on-link-close semantics.
- Key symbols/config: `burn_cpu()` drives perf samples; `test_perf_link()` creates a software CPU-clock perf event, uses `bpf_link_create(..., BPF_PERF_EVENT, ...)`, then checks `bpf_link_get_info_by_fd()` and `skel->bss->run_cnt`.
- Dependencies/integration: `test_perf_link.skel.h`, `testing_helpers.h` for `get_time_ns()`/`kern_sync_rcu()`, kernel perf_event API, and low-level link syscalls instead of skeleton attach helpers.
- Risks/study notes: timeout-based execution can be flaky on very slow systems; the RCU sync step is important to exclude in-flight callbacks after closing the link FD.
