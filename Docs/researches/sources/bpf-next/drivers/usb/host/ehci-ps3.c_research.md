# Research: sources/bpf-next/drivers/usb/host/ehci-ps3.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-ps3.c`
- Purpose/key symbols: PS3 system-bus EHCI driver with custom reset `ps3_ehci_hc_reset()` that forces big-endian MMIO and reprograms internal instruction registers after every controller reset (`ps3_ehci_setup_insnreg()`) to satisfy PS3 erratum 316. Probe manages hypervisor device open, DMA/MMIO regions, PS3 I/O IRQ binding, manual `ioremap()`, and a custom static `hc_driver`.
- Dependencies/integration/risks: Tied to PS3 firmware/hypervisor APIs (`ps3_open_hv_device`, DMA/MMIO regions, IRQ setup) and gated by `FW_FEATURE_PS3_LV1`. Risks are manual resource unwinding with many fail labels, static `dummy_mask` lifetime assumptions, and strong reliance on PS3-specific reset semantics.
