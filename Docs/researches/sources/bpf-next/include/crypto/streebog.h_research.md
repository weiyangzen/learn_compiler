# Research: sources/bpf-next/include/crypto/streebog.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/streebog.h`
Minimal public state definition header for Streebog-256/512: digest/block sizes plus 512-bit state words and aggregate `streebog_state`. Integration role is shared structure definition rather than a full API surface. Study note: no functions are exposed here, so consumers are expected to use implementation-specific wrappers elsewhere.
