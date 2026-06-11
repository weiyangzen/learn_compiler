# Research: sources/bpf-next/arch/arm64/boot/dts/mediatek/Makefile

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/mediatek/Makefile`
- Purpose: large Kbuild manifest for MediaTek ARM64 DTBs/DTBOs, including overlay-capable builds and composite DTB assembly.
- Important symbols/configuration: `dtb-$(CONFIG_ARCH_MEDIATEK)` lists many base DTBs and overlays (`.dtbo`); variables like `mt7986a-bananapi-bpi-r3-emmc-nand-dtbs := ...` define composite images assembled from a base DTB plus one or more overlays; `DTC_FLAGS_* := -@` enables symbol generation needed for overlay resolution.
- Dependencies/integration role: this is the build wiring for Mediatek board coverage and overlay packaging; combined targets such as `...-emmc-nand.dtb` depend on both the base tree and overlay fragments being built with compatible symbols.
- Risks/study notes: this file carries more logic than a simple DTB list, so ordering and naming matter; forgetting `-@` on an overlay-capable base DTS breaks overlay application; composite target variables are effectively build recipes encoded in Make syntax, not just inventory.
