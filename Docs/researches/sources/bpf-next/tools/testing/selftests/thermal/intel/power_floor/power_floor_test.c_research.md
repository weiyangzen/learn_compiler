# Research: sources/bpf-next/tools/testing/selftests/thermal/intel/power_floor/power_floor_test.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/thermal/intel/power_floor/power_floor_test.c`
Purpose: interactive/polling sysfs test for Intel power floor notifications on PCI device `0000:00:04.0`. Important symbols are the two sysfs attribute paths, signal handler `power_floor_exit()` that disables notifications, and the main loop that uses `poll(POLLPRI)` on the status attribute and prints updates. Integration role: manual/continuous monitoring selftest rather than a deterministic pass/fail harness. Risks/study notes: hard-coded device path and infinite loop make this environment-specific; several error paths exit without closing fds, and the signal handler ignores its parameter and is not async-signal-safe.
