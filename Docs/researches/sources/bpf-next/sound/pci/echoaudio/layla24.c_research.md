# Research: sources/bpf-next/sound/pci/echoaudio/layla24.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/layla24.c`
- Card-definition unit for Layla24. It exposes ASIC, monitor, nominal-level, digital mode, ADAT, MIDI, and 32-pipe topology for a larger external-box card.
- Important symbols/config: multiple ASIC firmware blobs (`FW_LAYLA24_*`), `ECHOCARD_HAS_MIDI`, `PX_NUM/BX_NUM = 32`, PCM rates `8000..96000` with `rate_max = 100000`.
- Dependencies: includes `layla24_dsp.c`, shared Echo DSP and GML code, `echoaudio.c`, and `midi.c`.
- Integration role: build wrapper for the most complex Echo24 card in this subset.
- Risks: multiple ASIC images plus external hardware make startup/mode-switch logic fragile; note the generous `rate_max` vs standard named rates.
- Study notes: pair with `layla24_dsp.c`; most complexity lives there.
