# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-a100.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-a100.c`
Main A100 PIO pinctrl driver with broad storage, display, audio, EMAC, CSI, and UART mux coverage.

Important symbols/configuration: `a100_pins[]` spans banks B through H; `a100_irq_bank_map[] = { 1, 2, 3, 4, 5, 6, 7 }`; descriptor sets `.irq_banks = 7`, explicit `irq_bank_map`, and `BIAS_VOLTAGE_PIO_POW_MODE_CTL`; probe uses `sunxi_pinctrl_init`; module OF table targets `"allwinner,sun50i-a100-pinctrl"`.

Dependencies/integration: standard sunxi shared core pattern; pin functions show cross-subsystem integration with NAND/MMC/SPI, LVDS/DSI/LCD, multiple I2S blocks, DMIC, EMAC, JTAG, and CSI.

Risks: high pin-function density means DT state conflicts are common; several pins are reused for debug/bist/pll lock, which are easy to misconfigure if copied blindly; explicit IRQ bank map means bank-to-GIC wiring is nontrivial.

Study notes: compared with older SoCs, the naming is cleaner and more domain-specific; the IRQ map and bias variant are key per-SoC facts to carry into any core-driver changes.
