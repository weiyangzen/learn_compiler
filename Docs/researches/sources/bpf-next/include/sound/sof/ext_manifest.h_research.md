# Research: sources/bpf-next/include/sound/sof/ext_manifest.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/ext_manifest.h`
Purpose: ABI for the unsigned SOF extended firmware manifest read by the host before DSP startup. Key items are version/build macros, manifest/element headers, typed elements for FW version/windows/compiler/debug ABI/config tokens, and `sof_ext_man_config_data`; depends on Linux types/bits and SOF info structs. Risks: this is binary tooling territory, and the manifest is explicitly unsigned, so consumers should treat it as metadata rather than trust anchor material.
