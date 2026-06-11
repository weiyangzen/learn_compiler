# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/phy.h

Source group: `group-002640-014b7d991b8f`
Grouped report: `Docs/researches/groups/group-002640-014b7d991b8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/phy.h`
Purpose: narrow public header for board-supported PHY implementations and a few PHY-specific LED/GPIO control helpers.

Important symbols/configuration: exports `falcon_sfx7101_phy_ops`, `falcon_qt202x_phy_ops`, and `falcon_txc_phy_ops`. It also defines Quake LED mode constants (`QUAKE_LED_*`) and TXC GPIO direction constants, plus function declarations for `tenxpress_set_id_led()`, `falcon_qt202x_set_led()`, and TXC GPIO setters.

Dependencies/integration role: this is the PHY implementation registry visible to Falcon board/NIC code. Board-specific init paths can choose one of these `ef4_phy_operations` tables and use the helper entry points for LED or GPIO manipulation.

Risks: the header is declarative only; LED/GPIO constants are magic-numbered hardware encodings, so using the wrong family helper with the wrong PHY would misprogram registers.

Study notes: this file is mostly an index into the PHY backends. The interesting implementation detail lives in `qt202x_phy.c`.
