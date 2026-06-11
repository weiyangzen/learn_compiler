# Research: sources/bpf-next/drivers/gpu/drm/exynos/regs-vp.h

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-vp.h`
- Purpose: register/bitfield header for the Exynos video processor used by the mixer for video planes.
- Important symbols: enable/reset/shadow update, mode selection for NV12/NV21 and tiled/linear memory, image sizes, source/destination geometry, scaling ratios, filter tables, and endian mode.
- Integration role: `exynos_mixer.c` uses it to configure the VP-backed overlay plane, especially for NV12/NV21 scanout with scaling/interlace handling.
- Risks/study notes: the header is smaller than others but still tightly coupled to interlace/tiled behavior; its mask macros assume caller-supplied values already fit hardware limits.
