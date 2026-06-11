# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_skip.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_skip.c`
- Purpose: checks that a perf-event BPF program can suppress or allow individual breakpoint samples, affecting both `SIGIO` and `SIGTRAP`.
- Key symbols/config: installs `handle_sigio()`/`handle_sigtrap()`, creates a `PERF_TYPE_BREAKPOINT` execute breakpoint on `test_function()`, enables `attr.sigtrap`, refreshes only one sample with `PERF_EVENT_IOC_REFRESH`, and toggles `skel->bss->ip`.
- Dependencies/integration: `test_perf_skip.skel.h`, `linux/hw_breakpoint.h`, async perf signaling via `fcntl(F_SETFL, O_ASYNC)` and `F_SETOWN_EX`, perf-event BPF attach.
- Risks/study notes: breakpoint perf support is architecture/kernel dependent and can skip; signal-count assertions depend on strict sample accounting and on BPF rejection not consuming the refresh budget.
