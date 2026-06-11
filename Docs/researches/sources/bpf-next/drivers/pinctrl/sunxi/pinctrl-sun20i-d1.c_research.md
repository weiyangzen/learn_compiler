# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun20i-d1.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun20i-d1.c`
Pinctrl driver for the Allwinner D1 main PIO block, implemented as one large static pin/function table plus a small descriptor and probe wrapper.

Important symbols/configuration: `d1_pins[]` enumerates PB/PC/PD/PE/PF/PG pins with per-mux functions and IRQ bank mappings; `d1_irq_bank_map[] = { 1, 2, 3, 4, 5, 6 }`; `d1_pinctrl_data` sets `io_bias_cfg_variant = BIAS_VOLTAGE_PIO_POW_MODE_CTL`; probe uses `sunxi_pinctrl_init_with_flags(..., SUNXI_PINCTRL_NEW_REG_LAYOUT)`; OF match is `"allwinner,sun20i-d1-pinctrl"`.

Dependencies/integration: depends on shared `pinctrl-sunxi.h` macros and core init helper; registers as a built-in platform driver and expects DT compatible matching.

Risks: the file is almost entirely declarative, so correctness depends on table accuracy; many pins multiplex between display, storage, audio, EMAC, UART, and debug roles, making DT pin state conflicts easy; new-register-layout flag means the core must interpret register offsets differently than older SoCs.

Study notes: D1 exposes dense multi-function reuse, especially around PB/PD/PE; IRQ routing is bank-mapped rather than assumed contiguous; the descriptor shows the minimal per-SoC contract the common core needs.
