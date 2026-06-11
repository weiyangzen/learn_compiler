# Research: sources/bpf-next/drivers/greybus/Kconfig

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/greybus/Kconfig`
Top-level Greybus configuration menu plus host-controller options. `GREYBUS` depends on `SYSFS`, `GREYBUS_BEAGLEPLAY` adds firmware loader/upload and serial-bus dependencies, and `GREYBUS_ES2` depends on USB.

Integration role is selecting the Greybus core and optional host drivers. The visible study note is that the Kconfig structure cleanly separates the protocol core from transport-specific host implementations.
