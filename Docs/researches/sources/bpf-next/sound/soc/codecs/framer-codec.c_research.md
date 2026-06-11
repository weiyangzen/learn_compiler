# Research: sources/bpf-next/sound/soc/codecs/framer-codec.c

Source group: `group-004287-b0d06e0e1245`
Grouped report: `Docs/researches/groups/group-004287-b0d06e0e1245_research.md`

## `sources/bpf-next/sound/soc/codecs/framer-codec.c`
- Platform ASoC codec wrapper for a generic `struct framer` device. It exposes one DAI and a carrier jack whose state follows framer link status.
- The main logic constrains PCM formats/channels from configured 8-bit TDM slots. `framer_dai_set_tdm_slot()` counts active tx/rx bits, `framer_dai_startup()` installs channel/format/frame-bit rules, and `framer_formats()` derives allowed ALSA formats from total time-slot width.
- Component probe initializes the framer, powers it on, registers an event notifier, and creates a jack named `"carrier"` or `"<prefix> carrier"`. Status changes are handled asynchronously by `carrier_work`.
- Risks/study notes: only slot width 8 is accepted; the DAI advertises only `DSP_B` as auto-selectable; jack status collapses framer link state into simple `LINEIN|LINEOUT` presence with no richer fault signaling.
