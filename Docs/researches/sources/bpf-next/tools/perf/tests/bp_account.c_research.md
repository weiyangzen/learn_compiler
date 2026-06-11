# Research: sources/bpf-next/tools/perf/tests/bp_account.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/bp_account.c`
- Purpose: validates breakpoint/watchpoint slot accounting and attribute mutation with `PERF_EVENT_IOC_MODIFY_ATTRIBUTES`.
- Important symbols/config: `__event()` builds breakpoint/watchpoint `perf_event_attr`s, `detect_cnt()` probes slot counts, `detect_ioctl()` checks ioctl support, `detect_share()` checks whether breakpoint/watchpoint resources share hardware slots, and `bp_accounting()` exercises mutation.
- Dependencies/integration: uses raw `sys_perf_event_open`, hardware breakpoint constants, and the perf test harness; architecture support is gated by `BP_ACCOUNT_IS_SUPPORTED`.
- Risks/study notes: resource detection is empirical and capped at 100 slots; results depend on architecture capabilities and kernel support for the modify-attributes ioctl.
