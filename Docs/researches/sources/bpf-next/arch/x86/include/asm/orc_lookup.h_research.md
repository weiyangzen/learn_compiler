# Research: sources/bpf-next/arch/x86/include/asm/orc_lookup.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/orc_lookup.h`
- Purpose: constants and declarations for the ORC unwind lookup acceleration table.
- Key symbols/config: `LOOKUP_BLOCK_ORDER`, `LOOKUP_BLOCK_SIZE`, arrays `orc_lookup[]`, `orc_lookup_end[]`, `LOOKUP_START_IP`, `LOOKUP_STOP_IP`.
- Dependencies/integration: used by the ORC unwinder to narrow searches in `.orc_unwind`.
- Risks: block size is a performance/footprint tradeoff; comments document why 256-byte blocks were chosen.
- Study notes: useful when studying unwinder lookup behavior rather than entry encoding.
