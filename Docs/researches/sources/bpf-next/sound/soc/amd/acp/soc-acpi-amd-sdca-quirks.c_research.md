# Research: sources/bpf-next/sound/soc/amd/acp/soc-acpi-amd-sdca-quirks.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/soc-acpi-amd-sdca-quirks.c`
- Purpose: optional SDCA-specific ACPI machine filter.
- Important symbols: `snd_soc_acpi_amd_sdca_is_device_rt712_vb()` walks `ctx->peripherals` and returns true if any entry matches `SDCA_QUIRKS_RT712_VB`.
- Dependencies/integration: exported for use as a `machine_check` callback in ACP70 ACPI machine tables.
- Risks: behavior is binary and table-driven; if `ctx` or peripheral enumeration is incomplete, machines will be skipped.
- Study notes: the comment makes clear this is a deliberate “pretend machine quirk” API, not the normal `snd_soc_acpi_mach *` callback signature.
