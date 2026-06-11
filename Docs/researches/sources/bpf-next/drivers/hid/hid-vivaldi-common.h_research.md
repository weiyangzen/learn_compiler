# Research: sources/bpf-next/drivers/hid/hid-vivaldi-common.h

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-vivaldi-common.h`
Purpose: small shared header declaring the Vivaldi helper entry points.

Important symbols/configuration: prototypes for `vivaldi_feature_mapping()` and exported `vivaldi_attribute_groups[]`.

Dependencies/integration: used by `hid-vivaldi.c`; intentionally opaque, keeping implementation details in the common C file.

Risks: minimal; the main contract is that callers must supply compatible driver data layout. Study notes: thin façade over the common helper module.
