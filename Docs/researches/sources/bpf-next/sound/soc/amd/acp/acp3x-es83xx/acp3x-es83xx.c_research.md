# Research: sources/bpf-next/sound/soc/amd/acp/acp3x-es83xx/acp3x-es83xx.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp3x-es83xx/acp3x-es83xx.c`
- Purpose: board-specific machine extension for ACP3x + ES8336/ES83xx systems, plugged into the generic ACP machine framework via `acp_mach_ops`.
- Important symbols: `struct acp3x_es83xx_private` tracks GPIOs, quirk bits, codec device, and dynamic mic routes; `acp3x_es83xx_init()` wires jack detection, ACPI GPIO mappings, and mic routes; `acp3x_es83xx_configure_link()` supplies codec link data; `acp3x_es83xx_probe()` is DMI-gated and discovers the codec device via ACPI.
- Dependencies/integration: depends on `acp-mach.h` ops hooks, ES83xx ACPI IDs from the ACP machine tables, ACPI GPIO software-node APIs, and ASoC DAPM/jack APIs.
- Risks: support is intentionally restricted to listed DMI systems, so unknown ES83xx laptops return `-ENODEV`; it stores a live `codec_dev` pointer in board-private state and manually manages that discovery path, so lifetime/refcount details matter; shared static `es83xx_jack` and card-level mutable GPIO state assume one active board instance style.
- Study notes: this file shows how `acp_mach_ops` is meant to extend the generic ACP machine layer without duplicating full link creation logic.
