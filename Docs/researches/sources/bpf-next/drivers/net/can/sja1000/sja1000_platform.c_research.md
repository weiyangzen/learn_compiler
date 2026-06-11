# Research: sources/bpf-next/drivers/net/can/sja1000/sja1000_platform.c

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/sja1000/sja1000_platform.c`
- Generic platform/of frontend for SJA1000: supports 8/16/32-bit spaced register mappings, DT parsing (`reg-io-width`, `nxp,*` clock/output properties), optional clock provider usage, and SoC/board-specific hooks via `struct sja1000_of_data` (`technologic`, `renesas`).
- Risks/study notes: `sp_rzn1_init()` sets `SJA1000_QUIRK_NO_CDR_REG | SJA1000_QUIRK_RESET_ON_OVERRUN`, but `sp_probe()` checks `priv->flags` for `IRQF_ONESHOT` before calling the OF init hook, so the overrun-reset quirk does not influence IRQ flags at that point; DT defaults are opinionated (`SP_CAN_CLOCK`, normal output mode, pulldown TX config, clock-out disabled, comparator bypass enabled).
