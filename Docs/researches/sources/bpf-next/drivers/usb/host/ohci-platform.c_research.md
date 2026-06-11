# Research: sources/bpf-next/drivers/usb/host/ohci-platform.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-platform.c`
- Generic platform-driver wrapper for OHCI controllers described by platform data or DT.
- Important symbols/config: private `struct ohci_platform_priv`, default power callbacks `ohci_platform_power_on/off()`, `platform_overrides`, `ohci_platform_probe()/remove()`, PM suspend/resume/restore, OF properties such as `big-endian-regs`, `big-endian-desc`, `big-endian`, `no-big-frame-no`, `remote-wakeup-connected`, and `num-ports`.
- Dependencies/integration: wires clocks, reset controls, runtime PM, DT parsing, `usb_ohci_pdata`, and generic `ohci_init_driver()`/`usb_add_hcd()`. Risks/study notes: this is the main generic DT entry point, so endianness flags and reset/power sequencing are especially important; compile-time BE Kconfig checks guard against invalid DT/runtime combinations.
