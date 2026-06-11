# Research: sources/bpf-next/drivers/greybus/control.c

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/greybus/control.c`
Greybus control-protocol client for one interface. It negotiates control protocol version, fetches bundle versions and manifests, sends connected/disconnected/disconnecting/mode-switch notifications, performs bundle/interface PM operations, and exposes control devices with vendor/product sysfs attributes.

Dependencies are Greybus connection and operation APIs plus protocol structs from headers not shown. Integration role is foundational: bundle PM and connection management above both call into this layer, and `gb_control_enable` is the capability gate that first brings up TX-only control connectivity and then records which optional control features are safe to use.
