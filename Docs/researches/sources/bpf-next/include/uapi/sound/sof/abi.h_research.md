# Research: sources/bpf-next/include/uapi/sound/sof/abi.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/sound/sof/abi.h`
Purpose: canonical SOF ABI version macros and compatibility tests. Integration is wide: all SOF headers/blobs can compare `SOF_ABI_VERSION` and `SOF_ABI_VERSION_INCOMPATIBLE`; risk is semantic-version discipline, since major mismatches are treated as incompatible.
