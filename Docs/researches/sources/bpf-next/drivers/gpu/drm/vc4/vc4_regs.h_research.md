# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_regs.h

Source group: `group-001821-8103c694ff4e`
Grouped report: `Docs/researches/groups/group-001821-8103c694ff4e_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_regs.h`
- Purpose: master register/bitfield catalog for V3D, HVS/scaler, PV, HDMI, TXP-adjacent blocks, plus common field helper macros shared across the driver.
- Important symbols/deps: `VC4_SET_FIELD`/`VC4_GET_FIELD` wrap Linux bitfield helpers; V3D register offsets feed perfmon/v3d/render code; HVS pixel-format/order enums and `SCALER_*`/`SCALER6_*` fields drive plane display-list generation; some macros select gen6 C vs D register layouts dynamically.
- Risks/study notes: macros such as `VC6_SET_FIELD`, `VC6_GET_FIELD`, `SCALER6(x)`, and `SCALER6_DISPX_*` implicitly require an in-scope `hvs`, so they are context-sensitive rather than pure constants; duplicated `SCALER6D_DISP0_*` defines indicate copy/paste churn in a file that acts as the hardware contract for most vc4 code.
