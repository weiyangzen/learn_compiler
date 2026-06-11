# Research: sources/bpf-next/arch/arm/boot/dts/nxp/ls/Makefile

Source group: `group-000690-de23b8b082c2`
Grouped report: `Docs/researches/groups/group-000690-de23b8b082c2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/ls/Makefile`
- Purpose: Build manifest for NXP Layerscape LS1021A DTBs and derived overlay-composed targets.
- Important symbols/configuration: `dtb-$(CONFIG_SOC_LS1021A)` enumerates base boards. The `*-dtbs += base.dtb overlay.dtbo` variables define composite outputs for HDMI/LVDS/RGB panel variants, followed by explicit `dtb-... += variant.dtb` lines to emit those final merged DTBs.
- Dependencies: Relies on the kernel DT overlay build rules recognizing `foo-dtbs` compound targets and `CONFIG_SOC_LS1021A`.
- Integration role: Encodes both plain-board builds and board-plus-display-overlay products for the TQMLS1021A/MBLS1021A platform family.
- Risks and study notes: Overlay target naming is part of the build contract; mismatches between `*-dtbs` variable names and emitted `dtb-*` names would break generated variant DTBs. This file is a good example of DT build-time composition, not just flat board listing.
