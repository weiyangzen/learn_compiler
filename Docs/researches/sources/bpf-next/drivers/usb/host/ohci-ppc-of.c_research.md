# Research: sources/bpf-next/drivers/usb/host/ohci-ppc-of.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-ppc-of.c`
- PowerPC OF-platform glue with a custom static `hc_driver` rather than override-based composition.
- Important symbols/config: `ohci_ppc_of_start()`, `ohci_ppc_of_hc_driver`, OF probe/remove, big-endian detection from compatibles `"ohci-bigendian"` / `"ohci-be"` / `"ohci-le"`, and special 440epx EHCI coexistence workaround after failed `usb_add_hcd()`.
- Dependencies/integration: uses OF address/IRQ helpers, generic core entry points (`ohci_init`, `ohci_run`, `ohci_stop`, hub/queue hooks), and PPC-specific BE flags. Risks/study notes: unlike most glue drivers it bypasses `ohci_init_driver()`, and the EHCI interaction workaround plus explicit IRQ mapping/disposal are worth tracing.
