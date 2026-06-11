# Research: sources/bpf-next/drivers/power/supply/sbs-manager.c

Source group: `group-003110-45086a98747f`
Grouped report: `Docs/researches/groups/group-003110-45086a98747f_research.md`

## `sources/bpf-next/drivers/power/supply/sbs-manager.c`
- Driver for SBS Smart Battery System Managers at address `0x0a`; it multiplexes up to four downstream smart batteries at `0x0b`, exposes manager charging state as a `power_supply`, and can optionally register a GPIO controller representing per-battery status bits.
- The central integration piece is `i2c_mux_core`: `sbsm_select()` writes a bitmask into `SBSM_CMD_BATSYSSTATE` to route access to one battery slot, while `sbsm_alert()` fans manager alerts out to child battery drivers and updates manager AC/charge-type state.
- Integration/risk notes: supports generic SBS managers and Linear LTC1760-specific fast-charge control via `SBSM_CMD_LTC`/`SBSM_BIT_TURBO`; probe insists on SMBus word-data support and fixed manager address `0x0a`. Study the alert propagation carefully, because it depends on child drivers implementing `alert()` and on the muxed child topology at runtime.
