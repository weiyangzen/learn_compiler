# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_bw.h

Source group: `group-001648-331e94aa6205`
Grouped report: `Docs/researches/groups/group-001648-331e94aa6205_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_bw.h`
- Purpose: public interface for the display bandwidth subsystem.
- Important symbols: global-state accessors `intel_atomic_get_old_bw_state()`, `intel_atomic_get_new_bw_state()`, `intel_atomic_get_bw_state()`, lifecycle hooks `intel_bw_init_hw()`, `intel_bw_init()`, `intel_bw_update_hw_state()`, and atomic validation `intel_bw_atomic_check()`.
- Integration role: exposes SAGV/QGV coordination hooks to the display atomic pipeline via `icl_sagv_pre_plane_update()`, `icl_sagv_post_plane_update()`, `intel_bw_pmdemand_needs_update()`, and `intel_bw_qgv_point_peakbw()`.
- Risks/study notes: the header intentionally keeps `struct intel_bw_state` opaque; understanding behavior requires reading `intel_bw.c`. API consumers must treat BW state as a global atomic object, not a per-CRTC resource.
