# Research: sources/bpf-next/tools/perf/tests/wp.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/tests/wp.c`
Purpose: watchpoint test suite covering read-only, write-only, read/write, and attribute-modification hardware breakpoints through `perf_event_open`. Important symbols are `WP_TEST_ASSERT_VAL`, `get__perf_event_attr`, `__event`, four `test__wp_*` cases, and `suite__wp`; dependencies include `perf_event_attr`, `PERF_EVENT_IOC_MODIFY_ATTRIBUTES`, arch conditionals, and direct `read`/`ioctl` syscalls. Risk/study notes: results are hardware- and kernel-support-dependent, many cases skip by architecture or `-ENODEV`, and the modify test mutates subtest skip reasons dynamically on `ENOTTY`.
