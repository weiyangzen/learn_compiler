# Research: sources/bpf-next/include/uapi/sound/skl-tplg-interface.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/sound/skl-tplg-interface.h`
Purpose: Intel Skylake DSP topology private-data interface types shared with topology/token parsers. It defines control-type IDs, channel/sample/module enums, and packed algorithm blob header `skl_dfw_algo_data`; integration is with SST/SKL topology tokens, and risks are enum/value stability plus bitfield packing.
