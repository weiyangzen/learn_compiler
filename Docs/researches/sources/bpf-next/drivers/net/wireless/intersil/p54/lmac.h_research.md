# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/lmac.h

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/lmac.h`
Purpose: protocol/ABI header for Prism54 LMAC control/data frames. Important symbols: control frame types, TX/RX header flags, interface IDs, and packed structs for RX/TX descriptors, setup, scan, LED, EDCF, stats, PSM, keycache, group filter, TIM, etc.; it also declares the shared firmware-operation helpers. Integration role: central contract between common driver code and firmware, used by both control-path builders and transport implementations. Risks/study notes: many structures are firmware-facing and version/frontend sensitive; callers must respect queue IDs, packed sizes, and semantic constraints like special queue meanings and firmware-owned beacon/scan slots.
