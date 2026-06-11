# Research: sources/bpf-next/samples/fanotify/Makefile

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/fanotify/Makefile`
- Purpose: builds the `fs-monitor` userspace sample.
- Key config: always builds `fs-monitor`; adds `usr/include` and `-Wall` to user compile flags.
- Integration: standalone userspace binary demonstrating fanotify filesystem error events.
