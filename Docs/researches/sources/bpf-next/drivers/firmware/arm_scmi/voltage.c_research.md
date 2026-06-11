# Research: sources/bpf-next/drivers/firmware/arm_scmi/voltage.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/voltage.c`
- Purpose: SCMI Voltage protocol implementation covering domain discovery, discrete/segmented level description, config get/set, and level get/set with optional async completion.
- Important symbols: domain/level bit masks, wire structs, `struct voltage_info`, iterator-based `scmi_voltage_levels_get()`, descriptor enumeration in `scmi_voltage_descriptors_get()`, and public ops `voltage_proto_ops`.
- Dependencies/integration/risk/study notes: depends on `iter_response_*` helpers, extended-name retrieval for protocol v2+, and `do_xfer_with_response()` when a domain supports async level set. Risks include domains being silently skipped on communication error during descriptor walk, signed voltage levels stored in `u32 levels_uv`, and negative-voltage detection relying on casting response words to `s32`.
