# Research: sources/bpf-next/sound/pci/au88x0/au88x0_eq.h

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_eq.h`
Purpose: Type definitions for EQ coefficient sets, hardware state, and software-side equalizer object.

Important symbols/configuration: `auxxEqCoeffSet_t` packs left/right biquad coefficients plus gains; `eqhw_t` tracks filter count and a mode flag; `eqlzr_t` holds bypass gains, enable flags, active coefficient set, and 20 cached band gains.

Dependencies: consumed by `au88x0_eq.c`; relies on kernel integer typedefs via broader includes.

Integration role: documents the software model used to map ALSA controls onto hardware EQ programming.

Risks: field names are mostly reverse-engineering placeholders (`this08`, `this54`, etc.), so semantic intent is not self-describing.

Study notes: `this10` is the effective band count per channel; the driver initializes it to 10 and mirrors that into `eqhw.this04`.
