# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_ethtool.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_ethtool.c`
- Purpose: ethtool implementation for PF, VF, and ENETC4 PPM devices: registers/stat dumps, RSS configuration, flow classification, coalescing, timestamping, wake-on-LAN, pause parameters, and MAC Merge state.
- Important symbols/configuration: large static register/counter tables drive `get_regs`, `get_strings`, and `get_ethtool_stats`; rev1 vs rev4 paths split in helpers like `enetc4_pf_get_ethtool_stats()`, `enetc4_mac_stats()`, `enetc4_rmon_stats()`; RSS control uses `si->ops->get_rss_table/set_rss_table`; flow steering uses `enetc_set_cls_entry()` plus `enetc_set_fs_entry()`; MAC Merge support centers on `ENETC_MMCSR`, `enetc_get_mm()`, `enetc_set_mm()`, and `enetc_mm_link_state_update()`.
- Dependencies/integration: depends on `enetc_hw.h` register map, phylink helpers, PTP discovery, and the PF/VF `si->ops` RSS backend chosen at probe time; `enetc_pf_common.c` installs the right `ethtool_ops` through `drvdata->eth_ops`.
- Risks/study notes: stats availability depends on PF/VF role, revision, pseudo-MAC state, and QBU capability; MAC Merge state is partly polled because hardware lacks a notification path; RSS key access is PF-only and uses different base registers by revision; flow classification support is limited to a subset of ethtool flow types and ignores some fields like ToS with warnings.
