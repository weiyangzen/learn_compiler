# Research: sources/bpf-next/sound/x86/intel_hdmi_audio.c

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/sound/x86/intel_hdmi_audio.c`
- Purpose: full ALSA/platform driver for Intel HDMI/DP LPE audio, including MMIO programming, PCM callbacks, HDMI/DP infoframe/channel allocation handling, hotplug, IRQ service, and runtime PM.
- Important symbols/configuration: module params `index`, `id`, `single_port`; hardware caps `had_pcm_hardware`; register access helpers; channel-allocation tables; PCM ops `had_pcm_ops`; probe path `__hdmi_lpe_audio_probe()`.
- Dependencies: ALSA core/control/jack APIs, DRM ELD/intel LPE audio platform data, runtime PM, DMA mapping, platform IRQ/MMIO resources, register/bit definitions from `intel_hdmi_audio.h` and `intel_hdmi_lpe_audio.h`.
- Integration role: i915 supplies platform data and hotplug notifications; this driver exposes one playback PCM per port, programs hardware registers on prepare/trigger, translates ELD speaker info to channel maps/infoframes, and reports jack state to ALSA.
- Risks: close path busy-waits on `substream_refcount` under repeated lock/unlock; hotplug and IRQ paths depend on careful reference counting through `had_substream_get/put`; register programming is hardware-specific and includes silicon-bug workarounds that are easy to regress. `had_pcm_hw_params()` currently logs buffer size but performs no negotiation/work.
- Study notes: the ring-buffer BD model is the core runtime mechanism; the long comment before `had_prog_bd()` is worth following closely. Also note the clear split between HDMI/DP transport specifics (`had_prog_dip`, CTS/N calculation) and generic ALSA plumbing.
