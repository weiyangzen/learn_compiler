# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_netdev.h

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_netdev.h`
- Purpose: Netdev-side control structures and configuration constants for CCMNI/DPMAIF integration.
- Important symbols: `NIC_DEV_MAX`, `NIC_DEV_DEFAULT`, `NIC_NAPI_POLL_BUDGET`, `struct t7xx_ccmni`, `struct t7xx_ccmni_ctrl`.
- Dependencies/integration: Pulls in DPMAIF control types and FSM notifier type; `t7xx_ccmni_ctrl` stores both DPMAIF callbacks and WWAN/FSM bookkeeping.
- Risks/study notes: `ccmni_inst` supports up to 21 interfaces, but default registration count is 2; dynamic WWAN link creation is expected to fill only a subset.
