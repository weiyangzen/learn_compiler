# Research: sources/bpf-next/drivers/platform/chrome/wilco_ec/Kconfig

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/Kconfig`
- Purpose: Kconfig menu for Wilco EC support and optional debugfs, event, and telemetry subdrivers.
- Important symbols/config: `WILCO_EC` requires `ACPI && CROS_EC_LPC && LEDS_CLASS && HAS_IOPORT`; optional `WILCO_EC_DEBUGFS`, `WILCO_EC_EVENTS`, `WILCO_EC_TELEMETRY` depend on the core symbol.
- Dependencies/config: core is x86-oriented but `COMPILE_TEST`-enabled; event support implies ACPI event forwarding; telemetry exposes `/dev/wilco_telem0`.
- Integration role: defines build-time composition for the Wilco EC stack.
- Risks: debugfs option explicitly allows raw EC access and is intended only for non-production/debug use.
- Study notes: the help text mirrors the runtime architecture in the source files: core mailbox plus optional ABI-facing children.
