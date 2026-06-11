# Research: sources/bpf-next/include/linux/crush/mapper.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/crush/mapper.h`
Mapping-side CRUSH API: rule lookup, `crush_do_rule()`, workspace sizing, and workspace initialization. It consumes `crush_map` and optional choose-args to compute placement results; callers must preallocate enough scratch space using `crush_work_size()` or risk incorrect/unsafe mapping state handling.
