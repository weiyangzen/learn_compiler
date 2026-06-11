# Research: sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_common_data.h

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_common_data.h`
Purpose: shared declarations for common hwmod objects, OCP interfaces, hwmod classes, and common attribute structures. Key content is a large `extern` surface for reusable OMAP2xxx blocks plus declarations for common classes like `l3_hwmod_class`, `l4_hwmod_class`, and `mpu_hwmod_class`. Dependencies are `omap_hwmod.h`, `common.h`, and `display.h`; this header is the linkage contract between common hwmod data and SoC-specific integration files. Risk/study note: it is declaration-only, so correctness depends on symbol/type alignment with definitions elsewhere; useful as the map of what the legacy hwmod layer expects to be globally shared.
