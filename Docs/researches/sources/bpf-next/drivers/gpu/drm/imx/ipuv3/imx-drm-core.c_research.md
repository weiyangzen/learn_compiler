# Research: sources/bpf-next/drivers/gpu/drm/imx/ipuv3/imx-drm-core.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/imx-drm-core.c`
- Purpose: component master and DRM device core for the IPUv3-based i.MX display subsystem.
- Important symbols/config: custom `imx_drm_atomic_check()` reruns modeset checks and assigns PRE/PRG channels via `ipu_planes_assign_pre()`; `imx_drm_atomic_commit_tail()` waits for flip completion and handles deferred plane disable.
- Dependencies: DRM atomic core/helpers, component framework, OF component matching, GEM DMA/fbdev helpers, and IPUv3 plane/CRTC code.
- Integration role: owns DRM device creation/registration, mode config/vblank setup, component bind/unbind, and dumb-buffer alignment policy.
- Risks: `compare_of()` contains special cases for CRTC and LDB matching; deferred plane-disable logic depends on `ipu_plane_disable_deferred()` after flip-done wait; `legacyfb_depth` is user-tunable and lightly validated.
- Study note: this is the policy center for the IPUv3 stack; read it before the per-block files to understand why later helpers force modesets or defer disable.
