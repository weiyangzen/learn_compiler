# Research: sources/bpf-next/drivers/usb/cdns3/gadget-export.h

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/cdns3/gadget-export.h`
- Purpose: config-gated gadget init export surface for Cadence cores.
- Important symbols: `cdnsp_gadget_init()` behind `CONFIG_USB_CDNSP_GADGET`, `cdns3_gadget_init()` behind `CONFIG_USB_CDNS3_GADGET`, and `-ENXIO` stub fallbacks.
- Dependencies/integration: lets shared core code compile regardless of whether gadget support for CDNS3/CDNSP is built.
- Risks/study notes: the stubs make missing gadget support a runtime error rather than a link error, which simplifies core code paths but pushes misconfiguration detection later.
