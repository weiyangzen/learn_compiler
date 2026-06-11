# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_irq.h

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_irq.h`
- Purpose: IRQ subsystem declaration header.
- Important symbols/config: exports `hbg_irq_init(struct hbg_priv *priv)`.
- Dependencies/integration: used from driver init.
- Risks/study notes: minimal, but marks IRQ setup as a separate subsystem from NAPI/ring init.
