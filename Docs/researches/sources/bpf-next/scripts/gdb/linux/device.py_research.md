# Research: sources/bpf-next/scripts/gdb/linux/device.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/device.py`
Helpers for enumerating buses, classes, devices, and device subtrees from driver-core lists and klists. Key pieces are `for_each_bus()`, `for_each_class()`, `bus_for_each_device()`, `class_for_each_device()`, `device_for_each_child()`, and the `lx-device-*` commands plus lookup functions. Dependencies are `CachedType`, `container_of`, and generic list iteration. Risks are that this is tightly coupled to driver-core internal layout and assumes the list topology is intact.
