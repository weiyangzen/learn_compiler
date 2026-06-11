# Research: sources/bpf-next/arch/powerpc/boot/treeboot-bamboo.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/treeboot-bamboo.c`
Purpose: Bamboo treeboot variant using PIBS memory-mapped MAC strings. Key symbols: `PIBS_MAC0/PIBS_MAC1`, `read_pibs_mac()`, `platform_init()`. Dependencies: local `strtoull`, `bamboo_init()`. Role: fixed-RAM boot path that reads two MAC addresses from fixed firmware memory and delegates to shared Bamboo init. Risks/study: assumes those addresses contain printable hex strings in the expected format.
