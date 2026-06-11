# Research: sources/bpf-next/arch/powerpc/include/asm/macio.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/macio.h`
MacIO bus/device/driver definitions for Apple ASIC-backed devices. It defines `struct macio_bus`, `struct macio_dev`, resource/IRQ accessor helpers, driver registration APIs, and a `struct macio_driver` with probe/remove/PM hooks. Dependencies include OF/platform-device infrastructure and optionally PCI; integration role is a custom bus layer over MacIO ASIC children. Risk/study note: `macio_dev` embeds a `platform_device`, so lifetime/resource management crosses MacIO and generic platform-device rules.
