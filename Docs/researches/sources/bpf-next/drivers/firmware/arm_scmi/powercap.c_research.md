# Research: sources/bpf-next/drivers/firmware/arm_scmi/powercap.c

Source group: `group-001289-2a5b3f2a34fd`
Grouped report: `Docs/researches/groups/group-001289-2a5b3f2a34fd_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/powercap.c`
- Purpose: SCMI Powercap protocol implementation for domain discovery, cap/PAI get/set, measurements, thresholded notifications, enable/disable semantics, and fastchannels.
- Important symbols/configuration: `struct powercap_info` holds domain count, notification command availability, per-domain runtime state, and static domain descriptors. `struct scmi_powercap_state` tracks `enabled`, `last_pcap`, measurement notification state, and thresholds. Supported version is `0x20000`. Event IDs map through `evt_2_cmd[]`.
- Dependencies: SCMI core transfer/helper ops, `notify.h`, `protocols.h`, MMIO fastchannel helpers, and SCMI tracepoints.
- Integration role: exports `scmi_powercap_proto_ops` for power cap consumers; initializes all domain descriptors eagerly and refuses protocol init if any domain is inconsistent. Registers cap-changed and measurements-changed notification support, with per-domain enablement and threshold programming.
- Risks: several stateful APIs index `pi->states[domain_id]` before validating `domain_id` via a domain lookup, notably in `scmi_powercap_cap_set()` and `scmi_powercap_cap_enable_set()`, so invalid IDs can lead to out-of-bounds access; measurement notifications require thresholds to be configured first, and the code treats missing thresholds as API misuse; disable/enable semantics are version-dependent and rely on cached `last_pcap`.
- Study notes: this is the richest example of message path plus fastchannel path plus notification path in one protocol. The most important split is between static capability data (`scmi_powercap_info`) and mutable runtime state (`scmi_powercap_state`).
