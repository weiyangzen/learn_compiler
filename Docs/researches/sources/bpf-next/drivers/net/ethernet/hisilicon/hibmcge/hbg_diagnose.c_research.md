# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_diagnose.c

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_diagnose.c`
- Purpose: pushes IRQ counts, link status, and stats to firmware/BMC through a message register window when a push request bit is set.
- Important symbols: `hbg_diagnose_message`, chunked sender `hbg_push_msg_send()`/`hbg_push_data()`, static ID maps `hbg_push_irq_list[]` and `hbg_push_stats_list[]`, and top-level `hbg_diagnose_message_push()`.
- Dependencies/integration: depends on `hbg_reg.h` message header/data registers, `hbg_ethtool.h` stats-offset macros, hardware accessors, and PHY state; invoked from `hbg_service_task()`.
- Risks/study notes: data marshalling is ABI-like because numeric IDs must match BMC-side pretty-print expectations; `hbg_push_data_u64()` casts `u64 *` to `u32 *`, so layout/endian assumptions matter; no locking around stats snapshot beyond avoiding reset state.
