# Research: sources/bpf-next/arch/powerpc/boot/cuboot-yosemite.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/cuboot-yosemite.c`
Purpose: Yosemite wrapper. Key symbols: `yosemite_fixups()` sets 440EP clocks, SDRAM size, quiesces two Ethernet MACs, and fixes two MAC aliases. Dependencies: 4xx/44x helpers. Role: similar to Sam440ep, but with different bus clock constant. Risks/study: hardcoded MMIO quiesce addresses and fixed clock inputs.
