# Research: sources/bpf-next/drivers/s390/cio/cio_inject.c

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/cio_inject.c`
Purpose: debugfs-driven artificial CRW injection mechanism for testing channel-report handling.

- Important symbols: static key `cio_inject_enabled`; single pending injected CRW in `crw_inject_data`; `crw_inject()` queues synthetic data then triggers `crw_handle_channel_report()`; `stcrw_get_injected()` emulates `stcrw` semantics for injected data.
- User interface: debugfs files `enable_inject` and `crw_inject`; the write format is seven hex fields matching CRW components.
- Dependencies: `cio_debugfs_dir`, static keys, `crw_handle_channel_report()`, and architecture `struct crw`.
- Integration role: test hook for CRW handling stack without hardware events.
- Risks: only one injected CRW can be pending; feature silently refuses unless static branch is enabled; parser is strict and returns `-EINVAL` on malformed input.
- Study notes: `crw_inject_write()` fills a real `struct crw`, so downstream handlers see normal CRW contents.
