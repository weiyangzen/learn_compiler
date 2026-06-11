# Research: sources/bpf-next/include/linux/usb/usb338x.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usb/usb338x.h`
Purpose: register and bitfield definitions for NetChip/PLX USB338x PCI USB device controller extensions. Important symbols: extra register offsets/bit positions plus packed register block structs for USB ext regs, FIFO regs, link layer, protocol layer. Dependencies: base `net2280.h`. Integration role: low-level ABI for controller drivers touching MMIO register layout directly. Risks: this is hardware ABI, so field offsets/packing are critical; many macros are bit positions rather than masks; duplicate semantic names (`SUPER_SPEED`, `SUPER_SPEED_MODE`) can confuse readers. Study notes: separate register structs map distinct functional blocks; callers likely combine with `readl/writel` plus shifts/masks from these defines.
