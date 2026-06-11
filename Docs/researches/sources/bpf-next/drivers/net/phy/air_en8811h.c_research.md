# Research: sources/bpf-next/drivers/net/phy/air_en8811h.c

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/air_en8811h.c`
- Purpose: driver for Airoha EN8811H and AN8811HB 2.5G PHYs, including firmware download, PBUS register access, LED offload, CKO clock provider registration, polarity configuration, autoneg, status decoding, and interrupt clearing.
- Important symbols: firmware filenames/constants (`EN8811H_MD32_*`, `AN8811HB_MD32_*`), PBUS helpers (`air_buckpbus_reg_*`, `air_write_buf()`), `en8811h_priv` for firmware version/LED/clock state, and dual `config_init` paths for EN vs AN silicon.
- Dependencies/integration: depends on phylib C45 support, firmware loader, common clock, PHY common property helpers, and vendor DT/fwnode polarity properties. Probe loads firmware immediately, marks missing `mmds_present` bits, initializes LED defaults, and may export a clock provider from the PHY node.
- Risks/study notes: firmware is not optional for bring-up here. `air_write_buf()` assumes blobs are 4-byte chunkable, and several PBUS reads in CRC-check paths ignore return values. Suspend/resume rely on clock context save/restore plus standard genphy PM; understanding that interaction is important if CKO state goes missing.
