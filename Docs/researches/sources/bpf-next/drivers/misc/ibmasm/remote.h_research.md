# Research: sources/bpf-next/drivers/misc/ibmasm/remote.h

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/remote.h`
- Purpose: MMIO offsets, queue helpers, packet layouts, and keysym constants for IBM ASM remote console input/video control.
- Important symbols/configuration: queue register macros (`get_queue_reader/writer`, `advance_queue_reader()`), `struct remote_input`, display-setting register address macros, and a large set of protocol key symbol constants.
- Dependencies/integration: used by `remote.c` and `ibmasmfs.c` to interpret queue contents and access remote-video settings.
- Risks/study notes: this is another protocol/hardware contract header; queue size and packet layout must stay synchronized with firmware.
