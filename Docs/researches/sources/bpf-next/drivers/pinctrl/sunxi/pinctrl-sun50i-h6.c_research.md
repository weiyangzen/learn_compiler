# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h6.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h6.c`
Main H6 pinctrl driver with explicit IRQ bank remapping and newer bias-control variant.

Important symbols/configuration: `h6_pins[]` spans A/B/C/D/F/G/H; `h6_irq_bank_map[] = { 1, 5, 6, 7 }`; descriptor sets `.irq_banks = 4`, explicit `irq_bank_map`, `.irq_read_needs_mux = true`, and `BIAS_VOLTAGE_PIO_POW_MODE_SEL`; probe is a standard `sunxi_pinctrl_init`.

Dependencies/integration: common sunxi core plus DT compatible `"allwinner,sun50i-h6-pinctrl"`; function tables cover EMAC, CCIR, multiple TS inputs, CSI, DMIC, multiple I2S domains, HDMI CEC/DDC, SIM, and JTAG.

Risks: sparse IRQ bank map means physical GPIO banks and IRQ banks are not 1:1; some pins omit explicit gpio_in/gpio_out entries and only list alternate functions, so table conventions matter; many multimedia muxes overlap heavily on bank D/H.

Study notes: H6 introduces richer hierarchical audio naming (`h_i2s*`) and is a good reference for the newer bias-register layout.
