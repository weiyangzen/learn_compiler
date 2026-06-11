# Research: sources/bpf-next/drivers/gpu/drm/exynos/regs-decon5433.h

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-decon5433.h`
- Purpose: register/bitfield header for Exynos543x DECON blocks, including common, internal, and TV-specific register layouts.
- Important symbols: offset macros for window registers, blending, interrupts, timing, trigger control, CRC, and clock gating; helper macros such as `VIDTCON*_*`, `BLENDERQ_*`, `WINCONx_*`, and `SHADOWCON_Wx_PROTECT()`.
- Integration role: provides the MMIO contract other DECON driver code would use to program windows, timing, blending equations, and update triggers.
- Risks/study notes: this is macro-dense and easy to misuse; `BLEND_NEW` is defined twice, which is harmless but noisy; many field macros accept raw values with minimal masking beyond width truncation, so callers must validate ranges.
