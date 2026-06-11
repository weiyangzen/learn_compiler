# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_ism.h

Source group: `group-001375-9515705b1532`
Grouped report: `Docs/researches/groups/group-001375-9515705b1532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_ism.h`
- Purpose: declares the ISM state machine types, config, record/history storage, and public APIs.
- Important symbols:
  - `enum amdgpu_dm_ism_state` and `enum amdgpu_dm_ism_event` define the FSM vocabulary.
  - `struct amdgpu_dm_ism_config` contains the frame-based filtering knobs: short-idle threshold, history size, entry count threshold, delay frames, old-history threshold, and `sso_num_frames`.
  - `struct amdgpu_dm_ism_record` stores idle-entry timestamp and duration; `struct amdgpu_dm_ism` combines config, current/previous state, ring buffer, and delayed works.
  - `ism_to_amdgpu_crtc()` is the container helper used throughout the implementation.
- Dependencies: only needs workqueue support plus forward declarations for CRTC and display-manager types.
- Integration role: stable interface for embedding one ISM instance into each `amdgpu_crtc`.
- Risks: `AMDGPU_DM_IDLE_HIST_LEN` hard-limits remembered idle history to 16 entries regardless of larger config values.
- Study notes: this header is enough to understand what policy is configurable versus what is hard-coded in the FSM implementation.
