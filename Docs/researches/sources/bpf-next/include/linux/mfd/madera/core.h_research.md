# Research: sources/bpf-next/include/linux/mfd/madera/core.h

Source group: `group-003776-cc84102df85f`
Grouped report: `Docs/researches/groups/group-003776-cc84102df85f_research.md`

## `sources/bpf-next/include/linux/mfd/madera/core.h`
- Purpose: internal shared state for Cirrus Logic Madera codec MFD drivers.
- Important symbols: `enum madera_type`, master-clock indices, GPIO function ID macros, notifier event bits, and `struct madera` with regmaps, supply/clock handles, IRQ chip linkage, DAPM linkage, headphone state, and notifier chain.
- Dependencies: clock, GPIO consumer, IRQ, regmap, regulators, mutexes, notifier infrastructure, and `madera/pdata.h`.
- Integration role: central object passed among MFD children for audio, IRQ, GPIO, micbias, and power-management coordination; GPIO function macros are the canonical mux values used by pin/GPIO code.
- Risks/study notes: this is internal-state heavy and spans many subsystems, so lock ordering around `dapm_ptr_lock`, notifier callbacks, and IRQ handling matters; `out_clamp`/`out_shorted` arrays are sized to `MADERA_MAX_HP_OUTPUT`, not total outputs.
