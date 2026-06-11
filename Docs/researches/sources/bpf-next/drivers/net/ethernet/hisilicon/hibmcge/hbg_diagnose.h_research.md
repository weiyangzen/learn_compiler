# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_diagnose.h

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_diagnose.h`
- Purpose: declaration for the diagnose push entrypoint.
- Important symbols/config: `hbg_diagnose_message_push(struct hbg_priv *priv)`.
- Dependencies/integration: included by `hbg_main.c`; tied to the service work loop.
- Risks/study notes: small header, but it marks diagnose as a periodic control-plane feature rather than a datapath path.
