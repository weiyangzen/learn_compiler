# Research: sources/bpf-next/include/sound/sof/dai-amd.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/dai-amd.h`
Purpose: AMD-specific SOF DAI configuration payloads. It defines packed config structs for ACP SSP-like links, ACP DMIC, and ACP SoundWire with rates/channels/TDM info; depends only on `sound/sof/header.h`. Integration role: selected via generic `sof_ipc_dai_config` union, so host and firmware must agree on exact DAI type-to-struct mapping.
