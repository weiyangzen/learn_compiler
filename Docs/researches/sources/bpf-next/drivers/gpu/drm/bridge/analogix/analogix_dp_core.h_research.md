# Research: sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix_dp_core.h

Source group: `group-001614-27c4170704da`
Grouped report: `Docs/researches/groups/group-001614-27c4170704da_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix_dp_core.h`
- Purpose: public/private interface header for the Analogix DP core implementation.
- Important symbols/configuration: timeouts and loop limits, DPCD helper macros, enums for training state/patterns/color/analog power, `struct video_info`, `struct link_train`, `struct analogix_dp_device`, and prototypes for all register-layer helpers.
- Dependencies: DRM bridge/crtc/DP helper headers and an external `struct analogix_dp_plat_data` from the public bridge API.
- Integration role: shared contract between the core state machine and the register-access layer; also exposes exported helpers to platform wrappers.
- Risks: state is spread across `video_info`, `link_train`, and platform callbacks, so misuse from wrappers can desynchronize the core; several enums encode hardware values implicitly.
- Study notes: this header is the best overview of the driver’s state model and the split between policy (`core.c`) and register mechanics (`reg.c`).
