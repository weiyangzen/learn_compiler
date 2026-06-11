# Research: sources/bpf-next/drivers/i2c/busses/i2c-brcmstb.c

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-brcmstb.c`
- Purpose: Broadcom STB/peripheral BSC adapter with chunked transfers through a small register window, interrupt or polling completion, optional atomic xfer path, and SoC-specific data register sizing.
- Important symbols/config: cached pseudo-register map `struct bsc_regs`, chunk helper `brcmstb_i2c_xfer_bsc_data()`, start/stop condition control in `brcmstb_set_i2c_start_stop()`, bus-speed table `bsc_clk[]`, `xfer_atomic` support, special `bcm2711_release_bsc()`.
- Dependencies/integration: supports three OF compatibles with different data register sizes and an HDMI-specific auto-I2C release path; exposes `I2C_FUNC_PROTOCOL_MANGLING`/`I2C_FUNC_NOSTART`; can run without IRQ by polling `iic_enable`.
- Risks/study notes: effective transfer size is `N_DATA_REGS * data_regsz`, so message chunking semantics differ between STB and peripheral variants; cached `bsc_regmap` fields are written back manually, so stale state handling matters; atomic mode disables IRQ and reuses the same logic in polling mode.
