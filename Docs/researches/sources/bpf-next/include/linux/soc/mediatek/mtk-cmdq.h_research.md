# Research: sources/bpf-next/include/linux/soc/mediatek/mtk-cmdq.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/mediatek/mtk-cmdq.h`
- Purpose: comprehensive public API for building and submitting MediaTek CMDQ/GCE command packets.
- Important symbols: address helpers, SPR indexes, logic-op enum, `cmdq_operand`, `cmdq_client_reg`, `cmdq_client`, and many packet-construction APIs for writes, masked writes, reads, logic ops, polling, events, jumps, DMA moves, and EOC.
- Dependencies/integration: depends on mailbox/CMDQ mailbox headers and is gated by `CONFIG_MTK_CMDQ`; disabled builds provide error stubs. `cmdq_client_reg` abstracts MMIO access by either subsystem ID or physical base.
- Risks/study notes: the API surface is broad and low-level; address-splitting (`CMDQ_ADDR_HIGH/LOW`) and internal register assignment are easy to misuse. Comments note that some polling instructions block all GCE threads, which is a major integration concern.
