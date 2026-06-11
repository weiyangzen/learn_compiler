# Research: sources/bpf-next/include/crypto/nh.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/nh.h`
Public NH hash primitive constants and one-shot API used by Adiantum. It documents the parameterization (little-endian, 32-bit words, 4 passes, 1024-byte max message segment) and exposes `nh()`. Study note: this hashes only one 1024-byte segment, so higher-level callers must segment longer messages themselves.
