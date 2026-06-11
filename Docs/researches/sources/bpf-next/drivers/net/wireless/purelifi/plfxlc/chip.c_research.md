# Research: sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/chip.c

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/chip.c`
- Purpose: thin hardware-control layer over the pureLiFi USB transport; owns chip init/release, beacon interval programming, radio power, rate setting, and RX/TX enable/disable.
- Important symbols: `plfxlc_chip_init`, `plfxlc_chip_release`, `plfxlc_set_beacon_interval`, `plfxlc_chip_init_hw`, `plfxlc_chip_switch_radio`, `plfxlc_chip_enable_rxtx`, `plfxlc_chip_disable_rxtx`, `plfxlc_chip_set_rate`.
- Dependencies/integration: wraps `plfxlc_usb_*` request helpers and is called from `mac.c` and `usb.c`; uses USB request IDs from `intf.h`.
- Risks/study notes: `dtim_period` and `type` parameters of `plfxlc_set_beacon_interval()` are unused; most functions trust USB helper return codes without extra state validation.
