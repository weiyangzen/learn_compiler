# Research: sources/bpf-next/drivers/firmware/arm_scmi/power.c

Source group: `group-001289-2a5b3f2a34fd`
Grouped report: `Docs/researches/groups/group-001289-2a5b3f2a34fd_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/power.c`
- Purpose: SCMI Power protocol implementation for power-domain enumeration, state set/get, and power-state change notifications.
- Important symbols/configuration: `struct scmi_power_info` stores domain count, stats area metadata, and notification capability; `struct power_dom_info` stores per-domain capabilities and name. Supported version is `0x30001`.
- Dependencies: SCMI core transfer/helper ops, `notify.h`, and `protocols.h`. Notification support is a single event type, `SCMI_EVENT_POWER_STATE_CHANGED`.
- Integration role: exposes `scmi_power_proto_ops` for consumers and registers POWER notification metadata so clients can subscribe per domain. Extended names are requested when protocol v3+ reports support.
- Risks: protocol init ignores the return value from `scmi_power_domain_attributes_get()` for each domain, so malformed domain metadata may not fail initialization; public getters like `scmi_power_name_get()` assume callers pass a valid domain index; async vs sync capability bits are stored but only synchronous request/response paths are implemented here.
- Study notes: compared with PERF/POWERCAP, this file is intentionally narrow. The useful path to study is how a simple protocol plugs into the same notification core with minimal custom code.
