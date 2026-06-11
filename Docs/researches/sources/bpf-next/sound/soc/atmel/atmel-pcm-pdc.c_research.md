# Research: sources/bpf-next/sound/soc/atmel/atmel-pcm-pdc.c

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/atmel/atmel-pcm-pdc.c`
Purpose: legacy PDC-based PCM engine for SSC devices without DMAengine usage. Important symbols are `struct atmel_runtime_data`, the ISR that refills current/next PDC descriptors, and the component ops that program `xpr/xcr/xnpr/xncr`; it integrates as the alternate backend used by `atmel_ssc_dai.c`. Risks/study notes: there is a global static `count` inside the IRQ path, pointer wrap/period chaining is hand-managed, and this file is much more stateful than the DMAengine variant.
