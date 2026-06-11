# Research: sources/bpf-next/drivers/phy/st/Kconfig

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/st/Kconfig`
- Purpose: STMicro PHY driver menu for MiPHY, picoPHY, ComboPHY, and STM32 USBPHYC blocks.
- Important symbols/config: `PHY_MIPHY28LP`, `PHY_ST_SPEAR1310_MIPHY`, `PHY_ST_SPEAR1340_MIPHY`, `PHY_STIH407_USB`, `PHY_STM32_COMBOPHY`, `PHY_STM32_USBPHYC`.
- Dependencies: architecture-specific gates, `GENERIC_PHY` selected by all; STM32 USBPHYC also depends on `COMMON_CLK`.
- Integration role: exposes multiple generations of ST PHY IP families.
- Risks/study notes: only the USB picoPHY option explicitly depends on `RESET_CONTROLLER`, though several drivers visibly use reset APIs.
