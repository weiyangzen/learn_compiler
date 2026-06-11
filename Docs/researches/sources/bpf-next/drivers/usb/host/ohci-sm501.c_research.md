# Research: sources/bpf-next/drivers/usb/host/ohci-sm501.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-sm501.c`
- SM501 bus glue using SM501 local memory for USB DMA and controlling SM501 power/interrupt mask registers.
- Important symbols/config: `ohci_sm501_init()/start()`, `ohci_sm501_hc_driver`, probe/remove, PM hooks, `usb_hcd_setup_local_mem()` with SM501 local memory resource, and `sm501_unit_power()` / `sm501_modify_reg()`.
- Dependencies/integration: manual resource reservation/ioremap, generic OHCI start/stop paths, and SM501-specific gate/IRQ management. Risks/study notes: local-memory behavior is essential here, because generic kernel buffers may need copying into controller-visible memory; power is enabled only after successful `usb_add_hcd()`.
