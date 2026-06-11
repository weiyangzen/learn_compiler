# Research: sources/bpf-next/arch/arm64/include/asm/rsi_smc.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/rsi_smc.h`
Purpose: canonical RSI ABI constants and SMC function IDs. It defines version encoding, result codes, all major RSI FIDs, destroyed-page flags/accept codes, and the 4K-aligned `struct realm_config`. Integration: base protocol contract for Realm-aware code; study note: the comments here are effectively the binary interface spec and must match firmware exactly.
