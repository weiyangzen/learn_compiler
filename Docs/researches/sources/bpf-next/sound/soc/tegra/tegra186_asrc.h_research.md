# Research: sources/bpf-next/sound/soc/tegra/tegra186_asrc.h

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra186_asrc.h`
- Purpose: Register map, bitfields, per-lane state structs, and SoC data definitions for the Tegra186/Tegra264 ASRC block.
- Key symbols/config: Defines per-stream offsets/stride (`0x80`), global registers, ratio-source values, ARAM base addresses, default threshold/compensation constants, and structs `tegra186_asrc_lane`, `tegra_asrc_soc_data`, `tegra186_asrc`.
- Integration/risks/study notes: This header is the hardware contract for the `.c` file; the distinction between `STREAM_MAX = 6` and the extra RX7 datapath in the driver is worth remembering when tracing DAI/widget numbering.
