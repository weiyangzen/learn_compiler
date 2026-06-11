# Research: sources/bpf-next/arch/mips/cavium-octeon/octeon_boot.h

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/octeon_boot.h`
- Purpose: bootloader ABI header for Octeon SMP/hotplug/kexec handoff structures and magic constants.
- Important symbols: `struct boot_init_vector`, `struct linux_app_boot_info`, `LABI_SIGNATURE`, `LABI_ADDR_IN_BOOTLOADER`, `AVAIL_COREMASK_OFFSET_IN_LINUX_APP_BOOT_BLOCK`, `BOOTLOADER_BOOT_VECTOR`.
- Dependencies/config: endian-conditional layout in `linux_app_boot_info`; used directly by `smp.c` and kexec/hotplug flows.
- Integration role: documents the fixed-memory protocol Linux uses to coordinate core startup/reset with the bootloader.
- Risks: structure layout is ABI-critical; offsets and addresses are hard-coded to bootloader conventions, so mismatches break hotplug/restart paths.
- Study notes: comments explicitly say this is a reduced copy of bootloader structures, which explains the offset macro for a specific field instead of a full shared definition.
