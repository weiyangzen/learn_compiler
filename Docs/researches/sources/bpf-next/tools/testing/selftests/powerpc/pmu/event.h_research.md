# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event.h

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event.h`
Purpose: shared event wrapper definition used across PMU tests. Important symbols/config: `struct event` embeds `struct perf_event_attr`, logical name, fd, fixed read-result tuple, and optional mmap sample buffer; declares all lifecycle helpers from `event.c`. Integration role: central test abstraction over raw perf fds. Risks/study notes: the comment explicitly ties `result` layout to `read_format`, so changing one without the other breaks reads.
