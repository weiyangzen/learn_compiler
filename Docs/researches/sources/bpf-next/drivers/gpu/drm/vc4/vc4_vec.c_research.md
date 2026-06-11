# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_vec.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_vec.c`
- Purpose: DRM encoder/connector driver for the VC4 SDTV VEC block, exposing PAL/NTSC-family composite output through atomic KMS.
- Important symbols: `struct vc4_vec`, `struct vc4_vec_variant`, `vc4_vec_tv_modes[]`, `vc4_vec_tv_mode_lookup()`, connector property handlers, and encoder hooks `vc4_vec_encoder_enable()`, `..._disable()`, `..._atomic_check()`.
- Configuration/modeling: large register define set maps VEC programming model; `vc4_vec_tv_modes[]` couples DRM TV modes plus `htotal` to hardware `CONFIG0/1` and optional custom subcarrier frequencies; legacy enum property maps old userspace values onto DRM TV mode state.
- Dependencies/integration: plugs into VC4 component framework, runtime PM, clocks, debugfs register dumps, and standard DRM helper layers (`connector_tv_check`, `drmm_encoder_init`, etc.); DT match selects DAC programming differences between BCM2835 and BCM2711.
- Risks/study notes: PAL vs PAL-60 is distinguished by `htotal`, so mode construction correctness matters; enable path mixes clock, PM, reset, and register sequencing, which is the likely failure surface for bring-up and suspend/resume issues.
