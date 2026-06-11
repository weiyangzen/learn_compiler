# Research: sources/bpf-next/arch/arm64/boot/dts/amlogic/Makefile

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/amlogic/Makefile`
Purpose: Amlogic DTB manifest plus overlay composition rules under `CONFIG_ARCH_MESON`. Important symbols are the many `dtb-$(CONFIG_ARCH_MESON)` entries and composite `*-dtbs := base.dtb overlay.dtbo` definitions for overlay-backed variants; integration is central to Meson board image generation, and risks are overlay/base mismatches and board explosion increasing maintenance cost.
