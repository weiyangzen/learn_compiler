# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_ctrl.h

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_ctrl.h`
- Purpose: public DP controller API and minimal state shared with higher-level display code.
- Important symbols: `struct msm_dp_ctrl { bool wide_bus_en; }`, lifecycle/on-off calls, IRQ helpers, PSR API, core clock gating API, constructor.
- Dependencies: DP AUX/panel/link headers and PHY forward declaration.
- Integration role: narrow contract used by DP display orchestration code to drive the controller without exposing private internals.
- Risks: public struct only contains `wide_bus_en`, so everything else is opaque and must be kept coherent through calls alone.
- Study notes: there is a declared `msm_dp_ctrl_irq_phy_exit()` prototype with no visible implementation in this subset.
