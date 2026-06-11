# Research: sources/binutils-gdb/sim/ppc/device.h

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/device.h`
Public API for the device model, mirroring creation, init phases, tree navigation, property typing/access, instance APIs, interrupt routing, IO/DMA/address attachment, ioctl, tracing, external handle conversion, and event queue access. Important type definitions are `device_unit`, `device_property`, typed property specs (`range_property_spec`, `reg_property_spec`, `ihandle_runtime_property_spec`), `access_type`, `attach_type`, and `device_ioctl_request`. Integration role is as the central contract every simulated device/bus/package code uses. Study notes: comments explain the intended Open Firmware semantics well; `device_base()` is declared but not visible in this subset’s implementation, so consumers likely rely on other translation units or inline configs.
