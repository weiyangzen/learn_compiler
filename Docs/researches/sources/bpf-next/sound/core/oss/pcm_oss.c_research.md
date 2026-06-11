# Research: sources/bpf-next/sound/core/oss/pcm_oss.c

Source group: `group-004208-9e7f33201e0f`
Grouped report: `Docs/researches/groups/group-004208-9e7f33201e0f_research.md`

## `sources/bpf-next/sound/core/oss/pcm_oss.c`
- Purpose: ALSA PCM-to-OSS emulation layer. It exposes OSS-style `dsp` device semantics and ioctls on top of ALSA PCM substreams, including open/release, parameter negotiation, read/write, poll, mmap, trigger control, and `/proc` setup overrides.
- Important symbols/configuration: module params `dsp_map`, `adsp_map`, `nonblock_open`; OSS/ALSA format translators `snd_pcm_oss_format_from()` and `snd_pcm_oss_format_to()`; hw-param helpers (`snd_pcm_hw_param_*`, interval refinement, `choose_rate()`); runtime state in `runtime->oss.*`; optional plugin path under `CONFIG_SND_PCM_OSS_PLUGINS`; procfs tuning under `CONFIG_SND_VERBOSE_PROCFS`.
- Dependencies: core ALSA PCM APIs (`snd_pcm_hw_refine`, `snd_pcm_kernel_ioctl`, `snd_pcm_lib_*`, mmap helpers), OSS constants from `<linux/soundcard.h>`, mixer OSS compatibility, and plugin helpers declared in `pcm_plugin.h`. Registration is wired through `snd_pcm_notify` callbacks from core PCM.
- Integration role: this is the OSS front-end for PCM devices. It converts OSS requests into ALSA hw/sw params, manages dual playback/capture substreams in `struct snd_pcm_oss_file`, and registers/unregisters OSS minors via `snd_pcm_oss_notify`.
- Risks: large concurrency surface around `params_lock`, `rw_ref`, mmap/read-write interaction, and open wait queues; extensive user copy paths and legacy ioctl semantics; many state-recovery branches for XRUN/SUSPEND/DRAIN; parameter calculations rely on byte/frame conversions and pow2 rounding, so off-by-one and overflow handling matter.
- Study notes: `snd_pcm_oss_change_params_locked()` is the central path; `snd_pcm_oss_write1()/read1()` implement fragment-buffered OSS semantics; `snd_pcm_oss_ioctl()` is the compatibility map; `snd_pcm_oss_poll()` and `snd_pcm_oss_mmap()` show how OSS readiness and mmap mode differ from normal ALSA behavior.
