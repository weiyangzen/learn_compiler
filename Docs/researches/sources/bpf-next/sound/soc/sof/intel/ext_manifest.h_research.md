# Research: sources/bpf-next/sound/soc/sof/intel/ext_manifest.h

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/ext_manifest.h`
- Purpose: declares Intel cAVS-specific extended-manifest data structures layered on top of generic SOF extended manifests.
- Important symbols: `enum sof_cavs_config_elem_type` defines token IDs for LPRO and inbox/outbox sizing; `struct sof_ext_man_cavs_config_data` is a packed header plus flexible array of `struct sof_config_elem`.
- Dependencies: includes generic `<sound/sof/ext_manifest.h>` types and is consumed by loader code that parses platform extension elements.
- Integration role: this header defines the on-disk/in-memory schema for unsigned Intel-specific firmware metadata that influences runtime configuration after firmware load.
- Risks/study notes: comments explicitly note this binary region is not signed; the packed flexible-array format is ABI-sensitive and any parser must validate sizes carefully.
