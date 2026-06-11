# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_audio.h

Source group: `group-001647-b91224bedd7e`
Grouped report: `Docs/researches/groups/group-001647-b91224bedd7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_audio.h`
- Purpose: public display-side audio interface for the i915 display code.
- Important symbols/configuration: declares hook setup (`intel_audio_hooks_init()`), config computation, codec enable/disable/get-config, CDCLK pre/post handlers, minimum CDCLK query, and init/register/deinit lifecycle.
- Dependencies: forward-declares `intel_display`, `intel_encoder`, `intel_crtc_state`, `drm_connector_state`; implementation lives in `intel_audio.c`.
- Integration role: used by other display code to remain decoupled from generation-specific audio implementation details.
- Risks: interface is thin and stateful; callers must respect sequencing implied by comments/implementation, especially enable-after-link-training and disable-before-port-off.
- Study notes: this header is the stable surface; all platform branching is deliberately hidden behind it.
