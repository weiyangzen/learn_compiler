# Research: sources/bpf-next/drivers/usb/host/ehci-xilinx-of.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-xilinx-of.c`
- Purpose/key symbols: Xilinx OF EHCI glue with a static `hc_driver` and a custom `port_handed_over` callback that emits explanatory warnings when unsupported LS/FS devices are attached. Probe maps OF resources, forces big-endian MMIO and descriptors, inspects `xlnx,support-usb-fs` to decide `has_tt`, and sets caps at `regs + 0x100`.
- Dependencies/integration/risks: Depends on OF resource/IRQ APIs and Xilinx-specific DT properties rather than generic platform data. Main risks are direct property casting with `of_get_property()` and reliance on fixed register/capability layout and endianness assumptions.
