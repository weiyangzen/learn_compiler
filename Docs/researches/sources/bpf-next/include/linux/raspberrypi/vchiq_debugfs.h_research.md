# Research: sources/bpf-next/include/linux/raspberrypi/vchiq_debugfs.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/raspberrypi/vchiq_debugfs.h`
Small debugfs facade for VCHIQ. It defines the `vchiq_debugfs_node` wrapper plus init/deinit and per-instance add/remove hooks; integration value is observability, with lifecycle correctness delegated to callers/implementation.
