# Research: sources/bpf-next/drivers/firmware/arm_scmi/clock.c

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/clock.c`
- Purpose: SCMI Clock protocol implementation with clock discovery, rate enumeration, rate set/get, enable/disable, parent selection, OEM config, permissions, and event notification handling.
- Important symbols/config: supported version `0x30000`; large command enum (`CLOCK_ATTRIBUTES`, `CLOCK_DESCRIBE_RATES`, `CLOCK_RATE_SET`, `CLOCK_PARENT_SET`, `CLOCK_CONFIG_GET`, etc.); state carriers `clock_info` and `scmi_clock_info`; protocol ops table `clk_proto_ops`; event tables `clk_events`/`clk_event_ops`.
- Dependencies/integration: built on generic SCMI xfer/iterator helpers, notification framework, and optional quirk framework (`SCMI_QUIRK(clock_rates_triplet_out_of_spec, ...)`); exports behavior through SCMI protocol registration macro.
- Risks: firmware response parsing is nuanced: discrete vs triplet rates, async set-rate completion, protocol-version-dependent config formats, parent permission checks, and extended-name/extended-config discovery. A malformed clock-rate descriptor can corrupt interpretation if checks are wrong.
- Study notes: initialization sequence is `scmi_clock_protocol_attributes_get` → allocate clock array → per-clock `scmi_clock_attributes_get` → `scmi_clock_describe_rates_get`; for v3+ it swaps in v2 config get/set helpers and optional parent/permission support.
