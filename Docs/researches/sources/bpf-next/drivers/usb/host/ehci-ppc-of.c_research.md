# Research: sources/bpf-next/drivers/usb/host/ehci-ppc-of.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-ppc-of.c`
- Purpose/key symbols: PPC Open Firmware EHCI platform driver with a statically defined `hc_driver`; probe maps resources from OF, optionally sets big-endian MMIO/descriptor flags, enables PPC440EPx BMT via `ppc44x_enable_bmt()`, and exposes AMCC USB2.3 workaround state through `ohci_hcctrl_reg` and `has_amcc_usb23`. Remove path may poke OHCI back into operational state with `set_ohci_hcfs()`.
- Dependencies/integration/risks: Depends on OF resource/IRQ APIs, PPC/44x-specific endian and errata support from `ehci.h`, and cross-controller coordination with an OHCI node. Risks are architecture-specific assumptions, direct use of `request_mem_region()` as an OHCI-loaded test, and no visible module init/exit in this excerpt.
