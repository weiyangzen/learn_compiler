# Research: sources/bpf-next/drivers/gpu/drm/radeon/ni_reg.h

Source group: `group-001780-1e637ddb1b6a`
Grouped report: `Docs/researches/groups/group-001780-1e637ddb1b6a_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/ni_reg.h`
- Purpose: register-offset and bitfield macro catalog for Northern Islands DCE5 display-side programming.
- Important symbols/configuration: defines blocks for input gamma/prescale/CSC (`NI_INPUT_GAMMA_CONTROL`, `NI_INPUT_CSC_CONTROL`, `NI_OUTPUT_CSC_CONTROL`), degamma/gamut/regamma, DP multi-stream engine timing/rate/slot assignment (`NI_DP_MSE_*`), and digital frontend/backend control (`NI_DIG_*`).
- Dependencies: pure macro header; consumers need Radeon register access helpers elsewhere.
- Integration role: shared source of numeric register ABI for NI display programming code. In the visible subset, `ni.c` does not directly use these macros, so this header mainly serves neighboring display code.
- Risks: several `NI_DP_MSE_*` helper macros are visibly malformed in this excerpt because the macro bodies use `x` but the macro names do not take an `(x)` parameter, which would make any use of them incorrect or uncompilable. Like most register headers, it is also dense with raw offsets and masks, so semantic mistakes are easy.
- Study notes: this file is a data dictionary, not logic. Treat it as the display-register namespace companion to the core 3D/PM register headers such as `nid.h`.
