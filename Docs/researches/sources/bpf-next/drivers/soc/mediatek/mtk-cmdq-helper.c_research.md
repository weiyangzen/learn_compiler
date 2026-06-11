# Research: sources/bpf-next/drivers/soc/mediatek/mtk-cmdq-helper.c

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mtk-cmdq-helper.c`
Purpose: helper library for building and submitting MediaTek CMDQ/GCE command packets over the mailbox framework.

Important symbols/config:
- `struct cmdq_instruction` models the packed hardware instruction format through unions/bitfields.
- Core lifecycle APIs: `cmdq_mbox_create/destroy()`, `cmdq_pkt_create/destroy()`.
- Instruction builders: write/read/poll/event/logic/jump/EOC helpers, including physical-address and subsys-aware variants.
- `cmdq_dev_get_client_reg()` parses `mediatek,gce-client-reg` DT data and chooses fast subsys writes or slower PA-based fallbacks.

Dependencies/integration:
- Depends on mailbox, DMA mapping, OF resource parsing, and public `linux/soc/mediatek/mtk-cmdq.h`.
- Used by MMSYS and mutex code for optional command-queue-backed register writes.

Risks/study notes:
- `cmdq_pkt_append_command()` intentionally increments `cmd_buf_size` even on overflow to report required size later; callers must recreate the packet if they hit `-ENOMEM`.
- `cmdq_pkt_jump_abs()` ignores its `shift_pa` parameter and uses `pkt->priv.shift_pa`; that parameter is effectively dead in this implementation.
- Several helpers rely on `pkt->priv.mminfra_offset`/`shift_pa` being filled by mailbox private data.
