# Research: sources/bpf-next/drivers/base/regmap/regmap-spmi.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-spmi.c`
- Purpose/integration: implements two SPMI regmap buses: “base” commands for 8-bit addresses and “extended” commands for 16-bit addresses, both with gather-write/read helpers that chunk transfers to match SPMI command limits. The exported init functions bind either `regmap_spmi_base` or `regmap_spmi_ext` directly to an `spmi_device`.
- Risks/study notes: both paths use `BUG_ON()` for register-buffer size assumptions, so misuse is treated as kernel programmer error rather than recoverable failure. The extended path optimizes differently above/below address `0xFF`, and the base write path special-cases register 0 with `spmi_register_zero_write()` for bandwidth.
