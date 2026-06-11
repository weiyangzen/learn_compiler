# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-a64.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-a64.c`
Main A64 pinctrl driver covering general-purpose, storage, display, camera, EMAC, audio, and external interrupt capable pins.

Important symbols/configuration: `a64_pins[]` spans banks B-H; descriptor sets `.irq_banks = 3`; probe uses plain `sunxi_pinctrl_init`; compatible is `"allwinner,sun50i-a64-pinctrl"`.

Dependencies/integration: uses the common sunxi descriptor/macro layer; integrates with DT through built-in platform driver registration.

Risks: many pins expose both peripheral and EINT roles, so IRQ usability depends on mux state; unlike some newer SoCs, there is no explicit IRQ map, so bank numbering is assumed simpler; several pins carry SIM, AIF/I2S, NAND/MMC, CCIR, and EMAC overlaps that must match board wiring exactly.

Study notes: A64 keeps the older hand-authored-table style but with ARM64-era peripherals; comparing it with H5 shows close lineage but differing bank/IRQ topology.
