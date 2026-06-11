# Research: sources/bpf-next/sound/pci/au88x0/au88x0_synth.c

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_synth.c`
Purpose: Early wavetable (WT) synthesis support and WT-to-mixer routing helpers.

Important symbols/configuration: `vortex_wt_setstereo`, `vortex_wt_setdsout`, `vortex_wt_allocroute`, `vortex_wt_connect`, `vortex_wt_SetReg`, `vortex_wt_init`. Several core helpers are forward-declared because they live in `au88x0_core.c`.

Dependencies: `au88x0_wt.h` register macros, FIFO/routing/mixer helpers from core, and `vortex_t` state.

Integration role: configures WT banks/voices and connects their outputs into normal playback mixers. PCM WT device support in `au88x0_pcm.c` depends on this.

Risks: file comment says WT DMA “does not run yet”; that matches the experimental feel. Register semantics are only partly known, and many commented-out helpers show missing high-level synthesis functions. The forward declarations indicate tight coupling to other translation units.

Study notes: `vortex_wt_SetReg()` is the central register abstraction; bank-level regs are accepted only for selected register IDs, voice-level regs otherwise. `vortex_wt_connect()` maps six WT routes per block into playback mixers.
