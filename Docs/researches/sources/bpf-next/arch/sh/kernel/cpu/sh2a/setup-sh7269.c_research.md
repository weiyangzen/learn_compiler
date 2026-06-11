# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7269.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7269.c`
- SH7269 setup is parallel to SH7264 but with different address map, more video/audio/RCAN/SDHI sources, and a different USB host MMIO base. Important data structures are again `vectors[]`, `groups[]`, `prio_registers[]`, `scif[0-7]_device`, `rtc_device`, and `r8a66597_usb_host_device`.
- Integration role is pure platform enumeration plus interrupt description; unlike SH7264 there is no USB port-power callback, only `r8a66597_platdata { .on_chip = 1, .endian = 1 }`. Risk areas are duplicated/odd vector values in `VDC4` entries and the dependence on exact four-IRQ ordering for SCIF resources.
