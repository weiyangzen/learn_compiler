# Research: sources/bpf-next/drivers/usb/cdns3/host-export.h

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/cdns3/host-export.h`
- Purpose: config-gated host init export surface for Cadence cores.
- Important symbols: `cdns_host_init()` declaration or `-ENXIO` stub, `cdns_host_exit()` stub.
- Dependencies/integration: included by `core.c` and `host.c` to hide host-role build variability.
- Risks/study notes: this header keys off `CONFIG_USB_CDNS_HOST`, while `core.c` selects host behavior using `CONFIG_USB_CDNSP_HOST` and `CONFIG_USB_CDNS3_HOST`; that visible config-name split is worth validating because it could create mismatched compile/runtime expectations.
