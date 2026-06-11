# Research: sources/bpf-next/drivers/extcon/extcon-lc824206xa.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-lc824206xa.c`
- Purpose: extcon + power-supply driver for the LC824206XA micro-USB switch using reverse-engineered register meanings.
- Important symbols: `struct lc824206xa_data`, `lc824206xa_work()` as the central state machine, `lc824206xa_charger_detect()` for charger-type refinement, and the `power_supply` `lc824206xa-charger-detect` exporting `ONLINE`, `USB_TYPE`, and `CURRENT_MAX`.
- Integration/deps: raw SMBus byte access, one IRQ, extcon states for host/charger/fast-charge modes, a required VBUS regulator, and an optional property `onnn,enable-miclr-for-dcp`.
- Risks/study notes: there is no remove callback and the work item is plain `INIT_WORK`, not devm-managed, so detach/unbind lifetime needs scrutiny. The driver treats some DCP cases as audio/mic-lane fast-charge routing, which is board-specific behavior hidden behind the property flag.
