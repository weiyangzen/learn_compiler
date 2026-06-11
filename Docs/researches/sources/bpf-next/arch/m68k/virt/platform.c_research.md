# Research: sources/bpf-next/arch/m68k/virt/platform.c

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/virt/platform.c`
Purpose: registers virtual-machine platform devices for goldfish TTY/RTC, QEMU control, and up to 128 `virtio-mmio` devices. `virt_platform_init()` also forces `min_low_pfn = 0` so goldfish-tty gets DMA-able memory. Risk is low, but it is tightly coupled to the boot ABI and fixed resource strides (`0x200` per virtio device).
