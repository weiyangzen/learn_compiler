# Research: sources/bpf-next/arch/arm/boot/dts/ti/omap/Makefile

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/boot/dts/ti/omap/Makefile`
Purpose: Large DT build manifest for TI OMAP/AM/DRA families, including overlays and build-time overlay-combination tests.

Important symbols/configuration: Per-family gates `CONFIG_ARCH_OMAP2/3/4`, `CONFIG_SOC_AM33XX/AM43XX/DRA7XX/OMAP5/TI81XX`; overlay bundle variables like `am335x-bonegreen-hdmi-00a0-dtbs`, `am57xx-evm-dtbs`, `am571x-idk-overlays-dtbs`; `dtb- += ...` “build time test only” outputs under `CONFIG_OF_ALL_DTBS`; `DTC_FLAGS_* += -@` enabling overlay symbol generation.

Dependencies/integration: Core manifest for many TI boards; overlay-enabled base DTBs require `-@` so `.dtbo` fragments can reference labels. Composite `*-dtbs` variables are Kbuild conventions for generating combined overlay test images.

Risks/study notes: This file mixes production DTBs, overlay objects, and synthetic build-test outputs, so edits can affect both shipped artifacts and CI-only coverage. Overlay support hinges on the explicit `DTC_FLAGS_*` lines; forgetting those would silently break overlay applicability.
