# Research: sources/bpf-next/sound/soc/img/img-spdif-out.c

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/img/img-spdif-out.c`
- Purpose: SPDIF playback CPU DAI driver with IEC958 status controls, reference-clock selection, reset handling, and DMAengine-backed transport.
- Important symbols: `struct img_spdif_out` stores clock/reset resources plus suspend snapshots; `img_spdif_out_controls` expose IEC958 playback mask/default state; `img_spdif_out_set_status()` writes CSL/CSH registers under spinlock; `img_spdif_out_hw_params()` picks 256x vs 384x reference-clock ratios and updates `IMG_SPDIF_OUT_CTL_CLK_MASK`; `img_spdif_out_reset()` preserves control/status across reset.
- Dependencies: requires reset `rst`, clocks `sys` and `ref`, runtime PM, and DMAengine PCM. Playback format is fixed to stereo `S32_LE`.
- Integration role: CPU playback endpoint for IMG SPDIF output, with user-visible channel-status programming suitable for consumer/professional SPDIF use.
- Risks: clock-rate negotiation is approximate and influenced by external clock consumers. Status writes are protected by a spinlock, but callers still need to respect reset/trigger timing.
- Study notes: the ALSA IEC958 control plumbing mirrors the input driver’s status inspection path, but here the values are writable and survive reset/suspend via cached register copies.
