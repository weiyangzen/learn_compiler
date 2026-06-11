# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-devlink.c

Source group: `group-002449-d47895d9322a`
Grouped report: `Docs/researches/groups/group-002449-d47895d9322a_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-devlink.c`
Purpose: devlink integration for DPAA2 Ethernet, especially parser-error traps and version reporting. Important symbols: generic trap/group tables, `dpaa2_eth_dl_get_trap()` mapping parser annotation bits to devlink trap IDs, `dpaa2_eth_dl_trap_group_action_set()` programming DPNI error behavior, and lifecycle helpers for devlink allocation/registration/port/trap registration. Dependencies/integration: depends on `dpaa2_eth_priv`, devlink core, DPNI error configuration, and private trap storage (`priv->trap_data`). Risks: per-trap action changes are intentionally unsupported; trap parsing relies on specific FAF bit positions in `struct dpaa2_fapr`; cleanup paths must coordinate multiple devlink registrations and heap allocations. Study notes: only one trap group is exposed here, focused on parser error drops, and switching group action toggles whether parser-marked frames are discarded or sent to the error queue.
