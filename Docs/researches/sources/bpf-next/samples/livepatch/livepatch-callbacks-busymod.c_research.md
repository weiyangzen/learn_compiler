# Research: sources/bpf-next/samples/livepatch/livepatch-callbacks-busymod.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/livepatch/livepatch-callbacks-busymod.c`
- Purpose: support module whose delayed work can stay busy long enough to demonstrate stalled livepatch transitions/callback timing.
- Key symbols: module param `sleep_secs`; `busymod_work_func()` sleeps then logs exit; init schedules delayed work immediately; exit cancels it synchronously.
- Dependencies/integration: target module for `livepatch-callbacks-demo.c`, specifically patching `busymod_work_func`.
- Risks/study notes: behavior is deliberately simple so livepatch state transitions are easy to observe in logs.
