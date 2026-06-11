# Research: sources/bpf-next/include/drm/drm_self_refresh_helper.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_self_refresh_helper.h`
Purpose: helper API for self-refresh-aware atomic CRTC state handling. Important symbols: `drm_self_refresh_helper_alter_state`, `drm_self_refresh_helper_update_avg_times`, init, and cleanup. Dependencies: atomic state and CRTC types only. Integration role: encapsulates bookkeeping around self-refresh entry/exit timing and state mutation; risks are invisible here but likely around calling order inside atomic commit paths. Study notes: this header is interface-only; behavior has to be learned from the helper implementation and CRTC driver usage.
