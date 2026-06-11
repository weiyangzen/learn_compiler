# Research: sources/bpf-next/drivers/usb/cdns3/cdnsp-pci.c

Source group: `group-003399-aed1088a57a0`
Grouped report: `Docs/researches/groups/group-003399-aed1088a57a0_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-pci.c`
- Purpose: PCI glue that assembles Cadence multi-function PCI resources into a shared `struct cdns`, then hands off to generic Cadence DRD/gadget initialization.
- Important symbols/config: BAR/function constants, `CHICKEN_APB_TIMEOUT_VALUE`, `cdnsp_get_second_fun()`, `cdnsp_pci_probe()`, `cdnsp_pci_remove()`, PM hooks, and the PCI ID table/driver registration.
- Dependencies: PCI core, platform resource management, Cadence core glue (`core.h`, `gadget-export.h`), and the shared `struct cdns` object populated across two PCI functions.
- Integration role: maps device MMIO/IRQ resources, pairs function 0 and function 1, sets `override_apb_timeout`, assigns `gadget_init = cdnsp_gadget_init`, then calls the higher-level `cdns_init()` once both halves are present.
- Risks: the two-function ownership model is subtle. Probe/remove behavior depends on whether the peer PCI function is already enabled, and shared allocation/freeing of `struct cdns` must stay balanced. BAR numbering differs by function role, so mistakes here would break MMIO routing.
- Study notes: this file is thin but important for platform assumptions. The APB timeout override links directly to the controller workaround used later in `cdnsp_gadget.c`.
