# Research: sources/bpf-next/include/crypto/sm3.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/sm3.h`
Public SM3 hash constants, IV words, state struct, and incremental/one-shot API. Integration role is the standard kernel-facing SM3 interface. Study is straightforward: the API mirrors SHA-family headers, with explicit final-time zeroization.
