# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth.h

Source group: `group-002450-87eda60c6db1`
Grouped report: `Docs/researches/groups/group-002450-87eda60c6db1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth.h`
- Purpose: shared driver ABI/header for DPAA2 Ethernet. It defines buffer sizes/layout, queue/channel/private structures, feature/version checks, SW annotation format, classification key helpers, and exported cross-file entry points.
- Important symbols/configuration: `struct dpaa2_eth_priv`, `dpaa2_eth_channel`, `dpaa2_eth_fq`, `dpaa2_eth_bp`, and `dpaa2_eth_swa` are the core state objects; buffer/headroom constants (`DPAA2_ETH_RX_HWA_SIZE`, `DPAA2_ETH_TX_HWA_SIZE`, `DPAA2_ETH_SWA_SIZE`, alignment macros) describe hardware-visible memory layout; `dist_fields` IDs and helper macros define hash/flow-steering field space.
- Dependencies: imports Linux netdev/XDP/devlink/DCB types plus DPAA2 management/control headers (`dpni.h`, `dpni-cmd.h`, `dpaa2-fd.h`, `dpaa2-io.h`) and local MAC/trace/debug headers.
- Integration role: this header is the contract between the main datapath, ethtool support, MAC support, AF_XDP helpers, devlink code, and PTP-aware transmit logic. Inline helpers like `dpaa2_get_fas/ts/fapr/faead`, `dpaa2_eth_needed_headroom`, and version predicates keep layout and capability logic centralized.
- Risks: `struct dpaa2_eth_swa` must remain within `DPAA2_ETH_SWA_SIZE`; annotation offsets and alignment macros are hardware ABI, so changes are high-risk; several behaviors depend on DPNI option bits and firmware version macros, so using the wrong predicate would silently misconfigure features.
- Study notes: read this before the `.c` files. It explains why Rx/Tx buffer offsets, taildrop thresholds, queue counts, XDP constraints, and classification key sizing look the way they do.
