# Research: sources/bpf-next/drivers/usb/cdns3/drd.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/cdns3/drd.c`
- Purpose: DRD/OTG hardware control for Cadence controllers: version detection, strap interpretation, IRQ setup, host/device bus requests, OTG-mode programming, and power-loss detection.
- Important symbols: `cdns_set_mode()`, `cdns_get_id()/get_vbus()`, `cdns_clear_vbus()/set_vbus()`, `cdns_is_host()/is_device()`, `cdns_drd_host_on/off()`, `cdns_drd_gadget_on/off()`, `cdns_drd_update_mode()`, `cdns_drd_init()/exit()`, `cdns_power_is_lost()`.
- Dependencies/integration: uses register layout and bit definitions from `drd.h`, core state from `core.h`, PM and PHY APIs, and exports helpers used by core role-switch and resume paths.
- Risks/study notes: version detection relies on register layout heuristics and DID checks; if silicon deviates, mode selection fails early. Mode transitions poll readiness bits with short timeouts and then program PHY mode, so bring-up failures tend to surface as timeout errors rather than richer diagnostics.
