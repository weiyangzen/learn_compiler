# Research: sources/bpf-next/drivers/net/bonding/bond_3ad.c

Source group: `group-002352-e3f0a5864e5e`
Grouped report: `Docs/researches/groups/group-002352-e3f0a5864e5e_research.md`

## `sources/bpf-next/drivers/net/bonding/bond_3ad.c`
- Purpose: IEEE 802.3ad / 802.1AX LACP implementation for bonding, including packet formats, port/aggregator state machines, partner negotiation, active aggregator selection, and statistics export.
- Important symbols/config: core state machines are `ad_rx_machine`, `ad_periodic_machine`, `ad_mux_machine`, `ad_tx_machine`, `ad_churn_machine`, plus selection logic `ad_port_selection_logic` and `ad_agg_selection_logic`; timer conversion is centralized in `__ad_timer_to_ticks()`; user-visible policy pivots on `bond->params` such as `ad_select`, `lacp_active`, `lacp_fast`, `min_links`, and `coupled_control`; exported entry points include slave bind/unbind, speed/link change handlers, RX indication, active aggregator info, stats fill, and the periodic work handler.
- Dependencies/integration: tightly integrated with `struct bonding`, `struct slave`, `BOND_AD_INFO`, `SLAVE_AD_INFO`, workqueues, RTNL/RCU/spinlock coordination, and bonding’s slave enable/disable helpers; LACP/marker frames are emitted through `dev_queue_xmit()` using a dedicated multicast MAC.
- Risks/study notes: correctness depends on lock discipline (`mode_lock`, RCU, RTNL) because RX indications and periodic work both touch the same state; aggregator reselection semantics differ by `ad_select` mode and contain several partner/no-partner edge cases; the file is state-machine heavy, so tracing `sm_vars` bit transitions is the most effective study path.
