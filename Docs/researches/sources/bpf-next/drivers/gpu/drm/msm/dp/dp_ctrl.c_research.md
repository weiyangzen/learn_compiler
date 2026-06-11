# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_ctrl.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_ctrl.c`
- Purpose: main DisplayPort controller implementation covering clocks/PHY, link training, stream start/stop, transfer-unit calculation, MSA setup, PSR, PHY test patterns, sink-request handling, and IRQ dispatch.
- Important symbols: `struct msm_dp_ctrl_private`; IRQ mask/ack helpers; mainlink enable/disable/reset; source-parameter and lane-mapping config; very large TU algorithm (`_dp_ctrl_calc_tu()` and helpers) that derives `REG_DP_TU`/valid-boundary programming; link-training stages `msm_dp_ctrl_link_train_1/2()` with fallback rate/lane downshifts; `msm_dp_ctrl_on_link()` and `msm_dp_ctrl_on_stream()` for bring-up; PSR enter/exit/config paths; sink-request handler for compliance patterns and link maintenance; clock init and bulk enable/disable.
- Dependencies: DRM DP helper APIs, PHY and OPP frameworks, clk bulk APIs, panel/link/AUX modules, register definitions, rational/fixed-point helpers, completion-based IRQ waits.
- Integration role: operational core of MSM DP output, orchestrating all controller-facing state transitions between a trained link, an active video stream, PSR, maintenance retraining, and compliance modes.
- Risks: TU math is hardware-specific and difficult to verify; many helper return values from `drm_dp_dpcd_write*()` are only partially checked; some recovery paths recalibrate/reset aggressively and depend on good HPD/link-state reporting; stream/link/core clock state booleans must remain consistent across many exits.
- Study notes: link training is performed first for LTTPRs in reverse order, then for the sink; `on_link()` purposely leaves training pattern active for compliance and clears it later in `on_stream()`; pixel clock is halved for wide-bus or YUV420 modes.
