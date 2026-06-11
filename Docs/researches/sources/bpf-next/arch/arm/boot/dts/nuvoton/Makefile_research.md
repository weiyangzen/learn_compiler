# Research: sources/bpf-next/arch/arm/boot/dts/nuvoton/Makefile

Source group: `group-000685-41fc2b8f2ad2`
Grouped report: `Docs/researches/groups/group-000685-41fc2b8f2ad2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nuvoton/Makefile`
- Purpose: Kbuild manifest for Nuvoton ARM device trees.
- Important configuration: two architecture gates, `CONFIG_ARCH_NPCM7XX` and `CONFIG_ARCH_WPCM450`, with five NPCM7xx DTBs and one WPCM450 DTB.
- Dependencies: standard DTB build rules and board `.dts` files.
- Integration role: partitions Nuvoton support by SoC family and enumerates supported platforms for each.
- Risks: the manifest is simple, but family-specific board coverage is manually curated; missing boards will not build unless added here.
- Study notes: unlike the Microchip/NXP trees, there is no subdirectory split inside this file.
