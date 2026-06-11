# Research: sources/bpf-next/include/linux/mailbox/mtk-vcp-mailbox.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mailbox/mtk-vcp-mailbox.h`
Defines a tiny MediaTek VCP mailbox ABI shared between IPC code and the mailbox driver. `MTK_VCP_MBOX_SLOT_MAX_SIZE` fixes the maximum slot size at `0x100`, and `struct mtk_ipi_info` carries the shared buffer pointer plus metadata (`len`, logical `id`, mailbox `index`, `slot_ofs`, RX `irq_status`).
Depends only on basic kernel integer types via includers; this header is an interface contract, not an implementation. Main risk is ABI drift or misuse of `msg`/`len`/`slot_ofs` by producers and consumers, because no validation helpers are provided here.
