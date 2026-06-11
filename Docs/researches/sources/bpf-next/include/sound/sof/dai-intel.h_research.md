# Research: sources/bpf-next/include/sound/sof/dai-intel.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/dai-intel.h`
Purpose: Intel SOF DAI ABI and SSP/DMIC-specific configuration knobs. Key items are SSP quirk/clock-control macros, `sof_ipc_dai_ssp_params`, HDA/ALH config structs, and rich DMIC global/per-controller structs; depends on `sound/sof/header.h`. Risks: this file is ABI-heavy and bitfield-by-macro driven, so incorrect quirk flags, clock control bits, or DMIC timing values directly change hardware behavior and are hard to debug.
