# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/pnic.c

Source group: `group-002444-23d960311936`
Grouped report: `Docs/researches/groups/group-002444-23d960311936_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/pnic.c`
- Purpose: Lite-On `LC82C168`/PNIC-specific internal NWay autonegotiation, link-change interrupt handling, and periodic link/media maintenance.
- Important symbols: `pnic_do_nway()`, `pnic_lnk_change()`, `pnic_timer()`. Media outcome is encoded into `dev->if_port`, `tp->full_duplex`, and `tp->csr6`.
- Dependencies/integration: uses Tulip core state (`struct tulip_private`, `tulip_restart_rxtx()`, `tulip_check_duplex()`, `tulip_refill_rx()`), CSR offsets from `tulip.h`, and is installed through `tulip_tbl[]` / `tp->link_change`.
- Risks: logic is register-magic driven (`0xB8`, `0x1F868`, `0x1F078`, raw CSR6 values) and mixes interrupt-driven link events with timer fallback. Timer code also temporarily disables IRQs to refill RX, which is subtle and easy to regress.
- Study notes: this file is best read alongside the `LC82C168` branches in `tulip_select_media()` and `tulip_up()`; together they define the full PNIC link state machine.
