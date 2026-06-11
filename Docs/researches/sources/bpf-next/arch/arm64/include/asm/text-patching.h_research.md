# Research: sources/bpf-next/arch/arm64/include/asm/text-patching.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/text-patching.h`
Purpose: prototypes for runtime instruction read/write/copy/set/patch helpers. It covers single-instruction access, literal `u64` writes, bulk copy/set, and multi-address patching. Risk: users must pair these with the right text synchronization/cache rules defined elsewhere.
