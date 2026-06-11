# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_ism.c

Source group: `group-001375-9515705b1532`
Grouped report: `Docs/researches/groups/group-001375-9515705b1532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_ism.c`
- Purpose: implements a per-CRTC idle-state-management finite-state machine that delays or enables display idle optimizations and deeper panel static-screen optimizations (SSO, PSR1/Replay-related behavior) based on recent activity.
- Important symbols:
  - FSM core: `dm_ism_next_state()` defines valid transitions among `FULL_POWER_RUNNING`, `FULL_POWER_BUSY`, `HYSTERESIS_WAITING`, `HYSTERESIS_BUSY`, `OPTIMIZED_IDLE`, `OPTIMIZED_IDLE_SSO`, and `TIMER_ABORTED`.
  - Timing heuristics: `dm_ism_get_idle_allow_delay()` computes hysteresis delay from recent short-idle history; `dm_ism_get_sso_delay()` computes frame-based SSO delay from stream timing.
  - State effects: `dm_ism_dispatch_power_state()` schedules/cancels delayed work, records idle durations, and invokes `dm_ism_commit_idle_optimization_state()`.
  - Public lifecycle: `amdgpu_dm_ism_commit_event()`, `amdgpu_dm_ism_init()`, `amdgpu_dm_ism_fini()`, `amdgpu_dm_ism_disable()`, `amdgpu_dm_ism_enable()`.
- Dependencies:
  - Uses CRTC/DM structures, delayed work, `ktime_get_ns`, DRM vblank interaction, DC idle-optimization toggles (`dc_allow_idle_optimizations`, `dc_post_update_surfaces_to_stream`), panel self-refresh helpers, and tracepoints (`trace_amdgpu_dm_ism_*`).
- Integration role: policy engine for balancing power savings against frequent activity such as cursor motion or short-lived idle windows. It coordinates OS vblank needs with DC-wide idle permission and panel self-refresh modes.
- Risks:
  - Correctness depends on callers holding `dm->dc_lock` around `amdgpu_dm_ism_commit_event()`.
  - Heuristics are frame-time-based; bad or missing stream timing disables delay logic or changes power behavior.
  - `dm_ism_commit_idle_optimization_state()` mixes per-CRTC and DM-global state (`active_vblank_irq_count`), so multi-CRTC interactions matter.
- Study notes:
  - `dm_ism_get_idle_allow_delay()` is the key behavior knob: repeated short idle episodes trigger an activation delay before allowing idle again.
  - `config->sso_num_frames < config->filter_num_frames` has special handling to skip an intermediate idle-allow state and go straight to SSO scheduling logic.
