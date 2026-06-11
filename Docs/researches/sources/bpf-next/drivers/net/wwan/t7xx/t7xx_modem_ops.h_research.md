# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_modem_ops.h

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_modem_ops.h`
- Purpose: Shared modem state/types for lifecycle, handshake, and reset control.
- Important symbols: `FEATURE_COUNT`, `enum hif_ex_stage`, `struct mtk_runtime_feature`, `struct t7xx_sys_info`, `struct t7xx_modem`, `enum reset_type`.
- Dependencies/integration: Bridges CLDMA (`t7xx_hif_cldma.h`) with PCI device state (`t7xx_pci.h`). `struct t7xx_modem` is the hub object referenced by FSM, port proxy, CLDMA, and netdev code.
- Risks/study notes: `feature_set[FEATURE_COUNT]` is raw per-feature policy state, not parsed metadata. `exp_id` is an accumulated bitmask guarded by `exp_lock`, so readers should treat it as stateful, not a single interrupt snapshot.
