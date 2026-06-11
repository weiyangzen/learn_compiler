# Research: sources/bpf-next/drivers/gpio/gpio-gw-pld.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-gw-pld.c`
Simple 8-bit I2C GPIO expander driver for Gateworks PLD hardware with open-drain semantics. Input mode is achieved by writing `1` to a bit in the single output shadow byte `out`, `get` reads the single input byte, and probe sets `I2C_M_IGNORE_NAK` because the hardware does not reliably ACK. Risks/study: there is no explicit direction query, all outputs default High-Z/input (`0xFF`), and read failures are collapsed to `0` in `gw_pld_get8()`, which can hide transport errors.
