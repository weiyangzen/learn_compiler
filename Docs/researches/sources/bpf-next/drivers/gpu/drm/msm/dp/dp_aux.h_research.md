# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_aux.h

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_aux.h`
- Purpose: public AUX/HPD API for the DP subsystem.
- Important symbols: registration, init/deinit/reconfig, HPD enable/mask/status helpers, ISR entry point, and object constructor/destructor.
- Dependencies: DRM DP helper and PHY forward declaration.
- Integration role: header boundary between DP controller/display code and AUX implementation.
- Risks: no explicit lifetime state in the API; callers must order `get/init/register` and `unregister/deinit/put` correctly.
- Study notes: `msm_dp_aux_enable_xfers()` is the policy switch that prevents detached external-DP AUX access.
