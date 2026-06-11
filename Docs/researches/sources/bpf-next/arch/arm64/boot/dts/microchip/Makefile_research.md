# Research: sources/bpf-next/arch/arm64/boot/dts/microchip/Makefile

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/microchip/Makefile`
Purpose: Kbuild manifest for Microchip arm64 DTBs. It declares which board DTBs are built when `CONFIG_ARCH_LAN969X` or `CONFIG_ARCH_SPARX5` is enabled.

Important symbols/configuration: `dtb-$(CONFIG_...) += ...` lines are standard device-tree build hooks. Boards listed are `lan9696-ev23x71a` and several `sparx5_pcb*` variants, including eMMC variants.

Integration role: this is the build-system entry point that makes those DTS targets visible to `make dtbs`. Risks are mostly omission/typo based: missing a board here means DTS exists but never builds in normal configs; wrong filename silently breaks packaging/build expectations.
