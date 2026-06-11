# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc4_debugfs.c

Source group: `group-002452-2ba28b968c42`
Grouped report: `Docs/researches/groups/group-002452-2ba28b968c42_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc4_debugfs.c`
- Purpose: debugfs introspection for ENETC4 MAC filtering state.
- Important symbols: `enetc_show_si_mac_hash_filter`, `enetc_mac_filter_show`, `enetc_create_debugfs`, `enetc_remove_debugfs`.
- Dependencies: debugfs/seq_file APIs, `enetc_pf.h`, `enetc4_debugfs.h`, ENETC4 register macros, and NTMP query API `ntmp_maft_query_entry`.
- Integration role: optional diagnostics layer for ENETC4 PF builds with `CONFIG_DEBUG_FS`; exposes a `mac_filter` file under a per-netdev debugfs directory.
- Risks: debugfs reads query live hardware and NTMP tables; failures are surfaced directly from `ntmp_maft_query_entry()`. Output depends on PF-private data obtained via `enetc_si_priv(si)`, so layout coupling exists.
- Study notes: useful for understanding how SI promiscuous mode, hash filters, and MAC address filter table entries are represented in hardware.
