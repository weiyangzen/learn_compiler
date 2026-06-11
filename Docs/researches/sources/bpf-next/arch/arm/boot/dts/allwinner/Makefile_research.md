# Research: sources/bpf-next/arch/arm/boot/dts/allwinner/Makefile

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/dts/allwinner/Makefile`
- Purpose: large board manifest for Allwinner sun4i/sun5i/sun6i/sun7i/sun8i/sun9i/suniv families, plus overlay-capable boards.
- Important symbols/config: many `dtb-$(CONFIG_MACH_SUN*)` lists, per-board `DTC_FLAGS_* := -@` for overlay symbol generation, and multi-DTB overlay bundles like `sun8i-h2-plus-orangepi-zero-interface-board-dtbs`.
- Dependencies/integration: consumed by Kbuild/dtc; board selection follows SoC-family `CONFIG_MACH_*` symbols rather than a single vendor-wide config.
- Risks/study notes: several DTB lists are visibly duplicated verbatim (`SUN4I`, `SUN5I`, `SUN6I`, `SUN7I`), which is likely redundant and worth auditing for duplicate build targets or maintenance drift.
