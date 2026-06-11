# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_mixer.h

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_mixer.h`
Declares mixer status, `struct sti_mixer`, creation/config APIs, and fixed mixer IDs (`STI_MIXER_MAIN`, `STI_MIXER_AUX`). Integration role: mixer is both MMIO block and DRM CRTC container via `to_sti_mixer()`. Study note: `GAM_MIXER_NB_DEPTH_LEVEL=6` is the z-order domain used by plane properties elsewhere.
