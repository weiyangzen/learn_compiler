# Research: sources/bpf-next/include/dt-bindings/phy/phy-pistachio-usb.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/phy/phy-pistachio-usb.h`
Purpose: reference-clock source selectors for the Pistachio USB PHY. Important symbols: `REFCLK_XO_CRYSTAL`, `REFCLK_X0_EXT_CLK`, `REFCLK_CLK_CORE`. Dependencies/integration: used by DT to describe where the PHY derives its reference clock. Risks/study notes: the `X0` spelling in `REFCLK_X0_EXT_CLK` stands out and should be treated as the canonical token, not “corrected” locally.
