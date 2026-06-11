# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_hw.h

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_hw.h`
Declares shared hardware helpers for engine enable/disable, destination format programming, PM, probe/remove, and watchdog. It formalizes the boundary between codec code and common hardware lifecycle. Study note: codec units are expected to call `cedrus_engine_enable` during `setup`, not at stream start.
