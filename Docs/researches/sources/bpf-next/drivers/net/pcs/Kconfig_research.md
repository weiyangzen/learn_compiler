# Research: sources/bpf-next/drivers/net/pcs/Kconfig

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/pcs/Kconfig`
**Purpose:** build-time menu for PCS drivers/libraries. **Important symbols/config:** `PCS_XPCS`, `PCS_LYNX`, `PCS_MTK_LYNXI`, `PCS_RZN1_MIIC`; some select `PHYLINK`, `PHY_COMMON_PROPS`, `REGMAP`, and gate on OF/ARCH_RENESAS. **Dependencies/integration:** controls which helper libraries/drivers become built/loaded under `drivers/net/pcs`. **Risks/study notes:** `PCS_LYNX` is tristate without prompt, implying selection by other configs; dependency mismatches would surface at Kconfig time, not runtime.
