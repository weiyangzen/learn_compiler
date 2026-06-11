# Research: sources/bcc/tests/python/test_attach_perf_event.py

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/test_attach_perf_event.py`
- Purpose: tests Python raw perf-event attachment API.
- Important symbols/config: builds `Perf.perf_event_attr`, uses enums `PerfType`, `PerfHWConfig`, `PerfSWConfig`, `PerfEventSampleFormat`, and attaches with `attach_perf_event_raw`.
- Dependencies: kernel-version decorators, helper decorators `mayFail`, hardware/software perf support.
- Integration role: validates that Python can configure raw perf attributes, including `sample_type=ADDR` and `precise_ip` for x86.
- Risks/study notes: hardware-event tests are explicitly flaky in CI/VMs; these are closer to environment validation than pure library regression tests.
