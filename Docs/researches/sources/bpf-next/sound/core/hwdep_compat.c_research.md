# Research: sources/bpf-next/sound/core/hwdep_compat.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/hwdep_compat.c`
- Purpose: 32-bit compat wrapper for hwdep DSP image loading.
- Important symbols: `struct snd_hwdep_dsp_image32`, `snd_hwdep_dsp_load_compat()`, compat dispatcher `snd_hwdep_ioctl_compat()`.
- Key behavior: copies the fixed header fields, converts 32-bit user pointer with `compat_ptr()`, then reuses native `snd_hwdep_dsp_load()`.
- Integration: native `PVERSION`, `INFO`, and `DSP_STATUS` ioctls are forwarded directly to `snd_hwdep_ioctl()` with compat-adjusted pointer; only `DSP_LOAD` needs a distinct 32-bit ABI command.
- Risks: structure layout must stay ABI-compatible; only visible fields are translated, so future format changes need a matching compat update.
- Study notes: this file is textually included from `hwdep.c`, mirroring the `control_compat.c` pattern.
