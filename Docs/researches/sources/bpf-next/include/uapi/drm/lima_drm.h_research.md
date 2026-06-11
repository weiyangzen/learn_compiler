# Research: sources/bpf-next/include/uapi/drm/lima_drm.h

Source group: `group-003863-f7347afbcaeb`
Grouped report: `Docs/researches/groups/group-003863-f7347afbcaeb_research.md`

## `sources/bpf-next/include/uapi/drm/lima_drm.h`
- Purpose: compact Lima DRM ABI for Mali-400/450 class GPUs, exposing parameter queries, GEM allocation/info, GP/PP task submission, waits, and lightweight context creation.
- Important symbols/configuration: GPU identification uses `enum drm_lima_param_gpu_id` and `enum drm_lima_param`; BO creation is `drm_lima_gem_create` with `LIMA_BO_FLAG_HEAP`; task inputs are `drm_lima_gp_frame`, `drm_lima_m400_pp_frame`, and `drm_lima_m450_pp_frame`.
- Important symbols/configuration: submission uses `drm_lima_gem_submit` with BO usage flags `LIMA_SUBMIT_BO_READ/WRITE`, pipe selection `LIMA_PIPE_GP/PP`, and optional explicit sync via `LIMA_SUBMIT_FLAG_EXPLICIT_FENCE` and syncobj handles.
- Dependencies: includes `drm.h`; relies on GEM handle semantics and DRM ioctl macros; frame payloads are register images rather than abstract descriptors.
- Integration role: userspace builds hardware-facing GP/PP frame state, allocates backing BOs, submits tasks against a context, and blocks on BO completion when CPU access is needed.
- Risks: frame structs look hardware-near and likely require exact generation-specific register layouts; PP frame type differs between Mali-400 and Mali-450; explicit sync semantics are narrow and depend on correct syncobj usage; timeouts are absolute nanoseconds.
- Study notes: this file is intentionally minimal. The most important distinction is that command submission passes prebuilt frame/register blocks, not a generalized command-stream or VM abstraction.
