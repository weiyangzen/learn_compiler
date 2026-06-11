# Research: sources/bpf-next/drivers/gpu/host1x/hw/debug_hw.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/debug_hw.c`
Contains shared opcode decoding and gather dump helpers for hardware debug output, then includes a generation-specific debug file and exports `host1x_debug_ops`. Dependencies are debug output helpers, job/CDMA structures, and register/opcode definitions selected by `HOST1X_HW`. Integration role: generic parser for push-buffer contents used by debugfs and timeout dumps. Study note: `show_channel_command()` is the compact opcode reference for this driver subset.
