# Research: sources/bpf-next/drivers/usb/cdns3/host.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/cdns3/host.c`
- Purpose: Cadence DRD host-role implementation that instantiates a child `xhci-hcd` platform device and applies Cadence/CDNSP-specific xHCI quirks.
- Important symbols: `xhci_cdns3_plat_start()`, `xhci_cdns3_resume_quirk()`, `xhci_plat_cdns3_xhci`, `xhci_plat_cdnsp_xhci`, `__cdns_host_init()`, `cdns_host_exit()`, `cdns_host_resume()`, `cdns_host_init()`.
- Dependencies/integration: depends on `drd.c` to turn host mode on/off, on xHCI platform headers for quirk structures, and on `struct cdns_role_driver` registration from `core.h`.
- Risks/study notes: initialization calls `cdns_drd_host_on()` before child-device allocation and does not roll it back until error unwind, so failure-path ordering matters. Quirk selection is version-sensitive and mutates copied `xhci_plat_priv`, including optional runtime-PM allowance.
