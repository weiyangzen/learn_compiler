# Research: sources/bpf-next/sound/soc/mxs/mxs-saif.h

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/mxs/mxs-saif.h`
Purpose: Register/macro header and private state definition for the MXS SAIF driver. Important symbols: register offsets, bitfield helpers, `MXS_SAIF_MCLK`, `struct mxs_saif` state (clock ownership, rate, underrun/overrun counters, running state), and exported `mxs_saif_get_mclk()` / `mxs_saif_put_mclk()`. Integration role: shared by the SAIF core and the SGTL5000 machine driver. Study note: the struct embeds both hardware configuration and runtime coordination for paired SAIF instances.
