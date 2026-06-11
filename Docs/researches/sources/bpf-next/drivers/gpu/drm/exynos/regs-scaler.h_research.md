# Research: sources/bpf-next/drivers/gpu/drm/exynos/regs-scaler.h

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-scaler.h`
- Purpose: register definition header for the Exynos scaler hardware.
- Important symbols: source/destination config/addresses/spans/positions, scale ratios, rotation, coefficient memories, CSC, timeout, blending, fill color, queue status, CRC, and shadow offset; helper macros `SCALER_GET/SET` encode/decode packed fields.
- Integration role: `exynos_drm_scaler.c` uses these macros for virtually every programmed register and interrupt/status check.
- Risks/study notes: this header exposes a large programming model, including features not exercised in the visible driver path such as coefficient RAM, blending, fill, and address queues; callers must keep shadow vs no-shadow register behavior straight.
