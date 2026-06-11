# Research: sources/bpf-next/sound/isa/msnd/msnd_pinnacle_mixer.c

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/msnd/msnd_pinnacle_mixer.c`
- Purpose: ALSA mixer/control implementation for the MSND driver, using shared-memory SMA fields and DSP AUX requests.
- Important symbols: `snd_msndmix_new()`, `snd_msndmix_setup()`, `snd_msndmix_force_recsrc()`, enum/mux handlers for `"Capture Source"`, and volume setters built around `update_volm`, `update_potm`, `update_pot`.
- Dependencies: `struct snd_msnd` flags and levels from [`msnd.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd.h), Pinnacle SMA offsets from [`msnd_pinnacle.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd_pinnacle.h), ALSA control core.
- Integration role: registered by `snd_msnd_attach()`, restores mixer state after DSP init/reset, and translates ALSA controls into a mix of direct shared-memory writes and DSP `HDEX_AUX_REQ` commands.
- Risks: `snd_msndmix_volume_put()` compares stored 16-bit level values against user percentages, so its `change` detection is logically wrong and may report changes inconsistently. Mixer writes assume SMA fields are valid for the current hardware type; mic control explicitly rejects Classic.
- Study notes: recsrc is represented as bitmask state (`MSND_MASK_*`) but exposed as a 2- or 3-state enumerated control depending on `F_HAVEDIGITAL`.
