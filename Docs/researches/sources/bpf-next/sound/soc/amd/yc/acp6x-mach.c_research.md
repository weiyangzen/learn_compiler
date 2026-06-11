# Research: sources/bpf-next/sound/soc/amd/yc/acp6x-mach.c

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/amd/yc/acp6x-mach.c`
Purpose: machine driver exposing one DMIC capture link (`acp_yc_pdm_dma.0` CPU/platform to `dmic-codec.0`). Important symbols are `acp6x_card`, the large `yc_acp_quirk_table`, and `acp6x_probe()`, which enables the card via ACPI (`AcpDmicConnected`, `_WOV`) or DMI; it integrates as the board-level child created by the PCI driver. Risks/study notes: the DMI table has duplicate entries, the card object is global mutable state, and `machine` is always `NULL` yet stored as card drvdata, so this file is mostly enablement glue rather than rich machine policy.
