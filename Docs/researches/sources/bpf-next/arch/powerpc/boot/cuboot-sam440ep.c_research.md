# Research: sources/bpf-next/arch/powerpc/boot/cuboot-sam440ep.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/cuboot-sam440ep.c`
Purpose: Sam440ep cuboot wrapper. Key symbols: `sam440ep_fixups()` sets 440EP clocks, SDRAM size, quiesces two Ethernet controllers at hardcoded MMIO addresses, then patches MACs. Dependencies: 4xx/44x helpers, `dt_fixup_mac_addresses()`. Role: shared boot path plus extra pre-kernel Ethernet shutdown. Risks/study: hardcoded controller addresses are board-specific and wrong DT/SoC variants would misbehave.
