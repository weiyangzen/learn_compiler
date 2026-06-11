# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-h3-r.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-h3-r.c`
Purpose: H3 R_PIO controller for the PL bank. Important configuration is `sun8i_h3_r_pins[]`, `pin_base = PL_BASE`, `irq_banks = 1`, `irq_read_needs_mux = true`, and `disable_strict_mode = true`, reflecting hardware where IRQ state reads depend on the pin being switched into the IRQ mux function. Integration is a normal `sunxi_pinctrl_init()` driver matched on `allwinner,sun8i-h3-r-pinctrl`. Risk/study note: any IRQ-debugging or register-read path must account for the mux dependency declared here.
