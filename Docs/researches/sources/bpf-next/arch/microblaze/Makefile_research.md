# Research: sources/bpf-next/arch/microblaze/Makefile

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/Makefile`
Purpose: MicroBlaze arch build logic, especially CPU feature flag derivation and image targets. It computes `CPU_MAJOR/MINOR/REV` from `CONFIG_XILINX_MICROBLAZE0_HW_VER`, sets HW mul/div/barrel/pcmp compiler flags, configures endianness flags, reserves `r31` for `current`, and defines `linux.bin`, `linux.bin.gz`, `linux.bin.ub`, and `simpleImage.<dt>` targets. Risks are build-time ABI sensitivity to Kconfig CPU features and embedded DTB target naming; study the interaction between `CONFIG_KERNEL_START`, `DTB`, and boot image recipes.
