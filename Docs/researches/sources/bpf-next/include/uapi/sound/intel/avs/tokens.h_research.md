# Research: sources/bpf-next/include/uapi/sound/intel/avs/tokens.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/sound/intel/avs/tokens.h`
Purpose: token ID registry for Intel AVS topology/manifest serialization. Integration is parser-driven: token meaning depends on enclosing structure group, and some IDs are intentionally reused across conditional path/template sections, so code must interpret tokens contextually rather than assume global uniqueness.
