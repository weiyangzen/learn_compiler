# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-cpld.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-cpld.h`
- Purpose: CPLD API surface.
- Important symbols: `cobalt_cpld_status()`, `cobalt_cpld_set_freq()`.
- Dependencies: `struct cobalt`.
- Integration role: consumed by V4L2 status logging and output enable path.
- Study notes: narrow interface; implementation detail stays in `.c`.
