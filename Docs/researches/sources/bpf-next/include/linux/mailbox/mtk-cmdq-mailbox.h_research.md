# Research: sources/bpf-next/include/linux/mailbox/mtk-cmdq-mailbox.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/mailbox/mtk-cmdq-mailbox.h`
- Purpose: MediaTek CMDQ mailbox command-format definitions and packet metadata.
- Important symbols: instruction-format constants (`CMDQ_INST_SIZE`, shifts, WFE bits), `enum cmdq_code`, `struct cmdq_cb_data`, `cmdq_mbox_priv`, `cmdq_pkt`, and helpers `cmdq_get_mbox_priv()` / `cmdq_get_shift_pa()`.
- Dependencies/integration: uses platform, slab, DMA, and mailbox channel types; packet buffers represent hardware command streams executed by GCE/CMDQ engines.
- Risks/study notes: command encoding is ABI-like with hardware, so bit definitions are critical; physical-address shift handling exists because some SoCs cannot fit full addresses directly in 32-bit command registers.
