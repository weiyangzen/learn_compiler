# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/bootx.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/bootx.h`
Purpose: defines the BootX-to-kernel boot information structure used on old Macintosh PowerPC systems. Dependencies/integration: mixes firmware/device-tree/framebuffer/ramdisk/command-line transport in a fixed binary layout; risk/study note: the structure is versioned and architecture-flagged, so historical bootloader compatibility depends on preserving these exact fields.
