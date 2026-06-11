# Research: sources/bpf-next/arch/powerpc/boot/treeboot-ebony.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/treeboot-ebony.c`
Purpose: treeboot Ebony entrypoint. Key symbols: `OPENBIOS_MAC_BASE`, `OPENBIOS_MAC_OFFSET`, `platform_init()`. Dependencies: fixed-RAM heap and shared `ebony_init()`. Role: passes firmware MAC locations directly to common Ebony logic. Risks/study: hardcoded OpenBIOS addresses and 128 MiB RAM assumption.
