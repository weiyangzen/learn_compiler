# Research: sources/bpf-next/drivers/input/input-poller.h

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/input-poller.h`
- Purpose: private header for polling helper APIs and sysfs attribute group exposure.
- Important symbols: opaque `struct input_dev_poller`, finalize/start/stop declarations, `input_poller_attribute_group`.
- Dependencies: `linux/sysfs.h`.
- Integration role: included by input core and any code that needs the poller lifecycle but not the struct layout.
- Risks/study notes: intentionally minimal; the actual allocator/setup API lives in `input.c`/`input-poller.c`, not here.
