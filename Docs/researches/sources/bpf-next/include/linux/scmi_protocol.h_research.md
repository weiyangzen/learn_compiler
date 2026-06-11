# Research: sources/bpf-next/include/linux/scmi_protocol.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/scmi_protocol.h`
- Purpose: primary in-kernel SCMI protocol contract header. It defines protocol-visible data models, protocol op vtables, driver registration types, notification report payloads, and protocol IDs for clients using the ARM SCMI stack.
- Important symbols/configuration: `struct scmi_handle` is the top-level client entrypoint; protocol-specific ops include `scmi_clk_proto_ops`, `scmi_perf_proto_ops`, `scmi_power_proto_ops`, `scmi_sensor_proto_ops`, `scmi_reset_proto_ops`, `scmi_voltage_proto_ops`, `scmi_powercap_proto_ops`, and `scmi_pinctrl_proto_ops`. Many bitfield helpers encode ABI details, e.g. power state macros, sensor config/interval decoding with `FIELD_GET()`, protocol/event enums, and `module_scmi_driver()` / `module_scmi_protocol()` for registration. `CONFIG_ARM_SCMI_PROTOCOL` gates real driver registration vs `-EINVAL` stubs.
- Dependencies/integration/risk/study notes: depends on core kernel types (`device`, `notifier`, `bitfield`) and forward-declared SCMI core objects; integration is explicitly handle-and-ops based, so protocol consumers acquire a protocol then call function pointers instead of linking to concrete implementations. Risks are ABI sensitivity and ownership/lifetime assumptions on returned pointers (`info_get` returns cached protocol-owned descriptors), plus many booleans/bitmasks that must match SCMI spec revisions exactly. Study `scmi_handle`, `scmi_device`, notification registration, and the sensor/perf structs first; they show how the kernel models SCMI as a transport-independent RPC layer.
