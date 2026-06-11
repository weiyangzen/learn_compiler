# Research: sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp_ethtool.c

Source group: `group-002398-15ef66195ca1`
Grouped report: `Docs/researches/groups/group-002398-15ef66195ca1_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp_ethtool.c`
- Purpose: ethtool control plane for ASP 2.0, including stats, WoL, RX flow classification for wake filters, EEE, and standard MAC/RMON/control stats.
- Important symbols/configuration: `bcmasp_ethtool_ops` exposes the full interface; `bcmasp_gstrings_stats[]` maps exported stat strings to shared RX-control registers or software counters; `bcmasp_set_wol()/bcmasp_get_wol()` merge MAC and PHY wake capabilities; `bcmasp_set_rxnfc()/bcmasp_get_rxnfc()` only support wake-oriented `ethtool_rx_flow_spec` rules.
- Dependencies: depends on `bcmasp.h` and per-interface register accessors from `bcmasp_intf_defs.h`; uses phylib ethtool helpers extensively.
- Integration role: this file is the user-facing configuration/diagnostics bridge. It exposes shared filter infrastructure from `bcmasp.c` and per-port statistics from `bcmasp_intf.c` through standard ethtool entry points.
- Risks: RX flow steering support is intentionally narrow: only `RX_CLS_FLOW_WAKE` rules and a fixed set of flow types are accepted, with programming deferred until suspend. Stats extraction from `struct bcmasp_mib_counters` depends on array order matching struct layout exactly.
- Study notes: wake filters are stored in software first, not written to hardware immediately. The WoL getters/setters intentionally combine PHY and MAC behavior, with the PHY’s SecureOn password taking precedence if supported there.
