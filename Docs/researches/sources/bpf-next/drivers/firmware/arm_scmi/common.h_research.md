# Research: sources/bpf-next/drivers/firmware/arm_scmi/common.h

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/common.h`
- Purpose: shared SCMI core header defining error translation, message header packing, transport abstractions, debug counters, notification hooks, and device/bus helper declarations.
- Important symbols/config: `scmi_error_codes` with `scmi_linux_errmap`; SCMI header bitfield helpers (`pack_scmi_header`, `unpack_scmi_header`, `MSG_XTRACT_*`); bus/device APIs; transport descriptors `scmi_transport_ops`, `scmi_desc`, `scmi_transport`; shared-memory and message-operation vtables; `DEFINE_SCMI_TRANSPORT_DRIVER` macro.
- Dependencies/integration: everything in the SCMI subtree depends on this contract; it is the glue between core protocol logic, transports, notification subsystem, and bus/device creation.
- Risks: ABI between SCMI core and transports is largely encoded here; incorrect assumptions about polling capability, max message size, or notification routing would cascade broadly. The static error map assumes contiguous negative firmware codes.
- Study notes: start here when mapping SCMI architecture. It shows the layering explicitly: protocol bus, protocol acquire/release, transport channels, raw xfers, debug accounting, shared-memory/message transport helpers, and generated transport-driver scaffolding.
