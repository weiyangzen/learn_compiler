# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-a23.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-a23.c`
Purpose: static main-pin controller for A23. The central artifact is `sun8i_a23_pins[]`, covering shared SPI/UART/I2S/NAND/MMC/LCD/LVDS/CSI/I2C/PWM muxing with `SUNXI_FUNCTION_IRQ_BANK(0x4, ...)`; `sun8i_a23_pinctrl_data` uses `irq_banks = 3` and `disable_strict_mode = true`. Integration is simple `sunxi_pinctrl_init()` plus a single OF compatible. Main risk is heavy resource sharing on low-pin-count banks, especially storage/display/camera overlaps, with strict-mode disabled so cross-client exclusivity is intentionally relaxed.
