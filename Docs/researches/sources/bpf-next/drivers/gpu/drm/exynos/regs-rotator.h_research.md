# Research: sources/bpf-next/drivers/gpu/drm/exynos/regs-rotator.h

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-rotator.h`
- Purpose: compact register definition header for the Exynos rotator block.
- Important symbols: offsets and masks for IRQ enable/status, format selection, flip/rotation bits, buffer addresses/sizes, crop position/size, and alignment/min/max helper macros.
- Integration role: `exynos_drm_rotator.c` uses it directly to program source/destination DMA and transform state.
- Risks/study notes: format support in the header is broader than what the driver actually switches on; helper macros like `ROT_ALIGN`, `ROT_MIN`, and `ROT_MAX` are generic and must be applied carefully.
