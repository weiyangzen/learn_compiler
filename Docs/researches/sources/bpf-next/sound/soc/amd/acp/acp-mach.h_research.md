# Research: sources/bpf-next/sound/soc/amd/acp/acp-mach.h

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-mach.h`
- Purpose: shared machine-driver header for ACP cards.
- Important symbols: enums for backend IDs, CPU endpoints, codec endpoints; `struct acp_mach_ops` for board-specific extension hooks; `struct acp_card_drvdata` for runtime card topology, clocks, quirks, ACPI machine data, and optional board-private state.
- Dependencies/integration: includes `acp_common.h`; exported helpers `acp_sofdsp_dai_links_create()` and `acp_legacy_dai_links_create()` are the main entry points used by machine drivers.
- Risks: inline `acp_ops_*` wrappers default to returning `1` when a callback is absent, which is unusual and can turn “hook not installed” into a hard failure if callers expect `0`.
- Study notes: `soc_mclk` and `tdm_mode` are the key booleans controlling most clocking/slot-format branches in `acp-mach-common.c`.
