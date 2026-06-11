# Research: sources/bpf-next/include/drm/intel/intel_lpe_audio.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/intel_lpe_audio.h`
Platform-data header for Intel HDMI LPE audio, with per-port ELD storage/config (`intel_hdmi_lpe_audio_port_pdata`) and aggregate pdata including a callback and spinlock. It depends on basic types and `spinlock_t`, and integrates as board/platform glue between display and low-power audio drivers; risks are the fixed 3-port B/C/D assumption and shared mutable pdata that must be protected by `lpe_audio_slock`.
