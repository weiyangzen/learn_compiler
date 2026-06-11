# Research: sources/bpf-next/sound/isa/msnd/msnd.h

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/msnd/msnd.h`
- Purpose: common hardware map and driver state definition for both Classic and Pinnacle/Fiji variants.
- Important configuration: register offsets (`HP_*`), DSP message/command IDs (`HIMT_*`, `HDEX_*`), SRAM queue/data layout (`DAPQ_*`, `DARQ_*`, `DSPQ_*`), and DSP/host pointer conversion macros like `PCTODSP_BASED()`.
- Core struct: `struct snd_msnd` holds hardware resources (`io`, `irq`, `base`, mapped queue pointers), runtime PCM state (`playDMAPos`, `captureDMAPos`, period sizes/rates), bitflags (`F_*`), and attached ALSA substreams.
- Dependencies: ALSA PCM types and Linux types/spinlocks; variant-specific headers extend the SMA/register space definitions rather than this struct.
- Risks: many hard-coded MMIO offsets and bit meanings are ABI-critical; incorrect `PCTODSP_*` conversions or queue sizes would corrupt DSP-visible memory. The single struct serves both hardware families, so wrong `type`/header pairing would misinterpret SMA layout.
- Study notes: use this header as the map when reading queue setup, interrupt message decoding, and mixer register writes.
