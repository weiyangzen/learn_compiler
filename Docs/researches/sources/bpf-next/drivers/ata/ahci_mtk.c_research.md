# Research: sources/bpf-next/drivers/ata/ahci_mtk.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_mtk.c`
- Purpose: minimal MediaTek platform glue that toggles a PHY-mode syscon bit, sequences three reset lines, and then hands off to the generic AHCI platform driver.
- Important symbols/config: `struct mtk_ahci_plat` stores optional `regmap` plus `axi/sw/reg` resets. `mediatek,phy-mode` DT property activates syscon-based SATA mode selection.
- Dependencies/integration: uses `syscon_regmap_lookup_by_phandle()`, reset control, and `ahci_platform_*` helpers. Port behavior is pure `ahci_platform_ops`.
- Risks/quirks: reset sequence is strict and stateful; failures midway can leave hardware partially reset. Driver assumes enabling SATA mode through `SYS_CFG` is sufficient when the DT property exists.
- Study notes: this is a straightforward example of a thin platform wrapper; most logic is resource preparation, not transport behavior.
