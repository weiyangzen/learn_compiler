# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa/dpaa_eth.h

Source group: `group-002449-d47895d9322a`
Grouped report: `Docs/researches/groups/group-002449-d47895d9322a_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa/dpaa_eth.h`
Purpose: shared internal definitions for the DPAA Ethernet driver family. Important symbols: FQ taxonomy (`enum dpaa_fq_type`), queue object `struct dpaa_fq`, buffer pool `struct dpaa_bp`, per-CPU accounting `struct dpaa_percpu_priv`, software-backpointer headroom object `struct dpaa_eth_swbp`, and main private state `struct dpaa_priv`. Dependencies/integration: pulls in QMan/BMan, XDP, FMan, MAC, and local trace definitions; exported declarations link `dpaa_eth.c`, `dpaa_ethtool.c`, and `dpaa_eth_sysfs.c`. Risks: internal API surface is wide and highly coupled; several layout assumptions (for headroom, per-CPU counts, queue arrays) are relied on by the datapath. Study notes: `dpaa_num_txqs_per_tc()` equals `num_possible_cpus()`, so total TX queue count scales as `DPAA_TC_NUM * CPUs`, and the header documents that `DPAA_TX_PRIV_DATA_SIZE` bounds the in-headroom software metadata.
