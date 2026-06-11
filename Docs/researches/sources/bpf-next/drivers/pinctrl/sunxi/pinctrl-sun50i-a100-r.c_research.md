# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-a100-r.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-a100-r.c`
Driver for the A100/R low-power PIO block (`PL` bank only).

Important symbols/configuration: `a100_r_pins[]` covers `L0-L11` with secure-domain style functions (`s_i2c0`, `s_uart0`, `s_jtag`, `s_pwm`, `s_cir`); descriptor sets `.pin_base = PL_BASE`, `.irq_banks = 1`, and `BIAS_VOLTAGE_PIO_POW_MODE_CTL`; probe calls plain `sunxi_pinctrl_init`; `MODULE_DEVICE_TABLE(of, ...)` indicates modular autoload support.

Dependencies/integration: depends on shared sunxi core, DT compatible `"allwinner,sun50i-a100-r-pinctrl"`, and the `PL_BASE` numbering convention for R_PIO pins.

Risks: only one bank is represented, so numbering/base mistakes would affect all external consumers; low-power-domain pins often have firmware/PM dependencies not visible here.

Study notes: this is a compact example of an `R` controller: separate compatible, shifted pin base, small table, and usually fewer mux choices than main PIO.
