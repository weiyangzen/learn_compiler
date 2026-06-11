# Research: sources/bpf-next/arch/arm64/include/asm/set_memory.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/set_memory.h`
Purpose: declarations for arm64 page attribute mutation APIs. It covers direct-map capability queries, valid/invalid transitions, direct-map noflush helpers, presence checks, and encrypted/decrypted toggles. Integration: used by core memory-attribute changes; study note: semantics of “noflush” and direct-map validity must be paired with the actual implementation/TLB rules elsewhere.
