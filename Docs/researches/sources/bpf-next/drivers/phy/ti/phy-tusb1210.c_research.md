# Research: sources/bpf-next/drivers/phy/ti/phy-tusb1210.c

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/phy/ti/phy-tusb1210.c`
- Purpose: ULPI PHY driver for TI TUSB1210/TUSB1211, handling reset/CS GPIO power sequencing, ULPI OTG mode configuration, optional eye-diagram register tuning, and optional charger-detection state machine on TUSB1211.
- Key symbols: `struct tusb1210`, `tusb1210_power_on/off()`, `tusb1210_set_mode()`, `tusb1210_probe_charger_detect()`, delayed-work state machine `tusb1210_chg_det_work()`, and vendor registers `TUSB1210_VENDOR_SPECIFIC2` / `TUSB1211_*`.
- Dependencies/integration/risk: depends on ULPI bus ops, optional GPIOs, PHY core mutex for serialized ULPI access, optional power-supply framework, and parent runtime PM during charger detection. Risks are charger detection relying on a hard-coded charger power-supply name list, repeated reset-based recovery on ULPI errors, and stateful restoration of `OTG_CTRL`/vendor register values after detection.
