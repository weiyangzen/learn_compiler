# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_clocking.c

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_clocking.c`
- Purpose: implements clock-tree and pad/delay configuration for SJA1105/SJA1110 ports across MII, RMII, RGMII, plus SJA1110 microcontroller clock disabling.
- Important symbols/configuration: packed CGU/pad structs (`sja1105_cgu_idiv`, `sja1105_cgu_pll_ctrl`, `sja1105_cgu_mii_ctrl`, `sja1105_cfg_pad_mii`, `sja1105_cfg_pad_mii_id`, `sja1110_cgu_outclk`) and their packers; per-interface setup helpers (`sja1105_mii_clocking_setup`, `sja1105_rmii_clocking_setup`, `sja1105_rgmii_clocking_setup`); exported entry points `sja1105_clocking_setup_port`, `sja1105_clocking_setup`, `sja1105pqrs_setup_rgmii_delay`, `sja1110_setup_rgmii_delay`, `sja1110_disable_microcontroller`.
- Dependencies: `sja1105_xfer_buf()` SPI register transport, register-address tables in `priv->info->regs`, static config entries for XMII mode and MAC speed, and kernel packing helpers.
- Integration role: translates abstract per-port PHY interface/speed/delay configuration into CGU and pad-register programming; reused by higher-level setup and phylink reconfiguration paths.
- Risks: RGMII delay programming is hardware-specific and intentionally two-stage on P/Q/R/S due to delay-line relock behavior; accepted IDIV factors are narrowly constrained; many register writes are skipped silently when a register address is marked reserved for that chip family.
- Study notes: follow `sja1105_clocking_setup_port()` first, then drill into interface-specific helpers; the code is mostly a hardware programming cookbook wrapped behind `sja1105_info`.
