# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-ufs.c

Source group: `group-002978-c11dc3c4005e`
Grouped report: `Docs/researches/groups/group-002978-c11dc3c4005e_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-ufs.c`
Purpose: minimal MediaTek UFS MPHY driver that only manages clocks and transitions the PHY between active and deep-hibernation register states.

Important symbols/configuration:
- `struct ufs_mtk_phy` holds MMIO base, device pointer, and two required clocks: `"unipro"` and `"mp"`.
- `ufs_mtk_phy_set_active()` and `ufs_mtk_phy_set_deep_hibern()` directly toggle PLL/CDR/SQ/DIFZ control bits.
- `ufs_mtk_phy_ops` only implements `power_on` and `power_off`; there is no explicit `init` or mode-setting path.

Dependencies:
- Generic PHY framework, MMIO resource 0, bulk clocks, and `phy-mtk-io.h` bit helpers.

Integration role:
- Acts as a simple PHY provider for a UFS controller node using `of_phy_simple_xlate`; consumers get one PHY instance with fixed behavior.

Risks:
- No polling/verification after register writes, so hardware state transitions are assumed.
- Clock enablement errors are handled, but register sequencing failures would be silent.
- Driver is tightly coupled to the single compatible `"mediatek,mt8183-ufsphy"` in this visible code.

Study notes:
- The file is intentionally narrow: focus on the active/deep-hibernation bit choreography and the fact that power sequencing, not dynamic reconfiguration, is the core responsibility.
