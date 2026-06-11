# Research: sources/bpf-next/include/linux/extcon.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/extcon.h`
Consumer-facing extcon framework header. It defines connector type bits, connector IDs (`EXTCON_USB`, `EXTCON_DISP_DP`, etc.), property IDs/ranges per connector class, `union extcon_property_value`, and notifier/query/device-lookup APIs gated by `CONFIG_EXTCON`. Integration is cross-subsystem signaling for cable/charger/jack/display attachment state and properties. Dependencies are mostly device core and optional DT lookup. Risks are ID/property namespace rigidity and the many no-config stubs: callers must distinguish “feature absent” from “state false.”
