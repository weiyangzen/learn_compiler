# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc.h

Source group: `group-002452-2ba28b968c42`
Grouped report: `Docs/researches/groups/group-002452-2ba28b968c42_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc.h`
- Purpose: shared ENETC core interface and data structures for rings, software descriptors, SI/device metadata, offload flags, and exported helpers.
- Important symbols: `struct enetc_tx_swbd`, `struct enetc_rx_swbd`, `struct enetc_bdr`, `struct enetc_bdr_resource`, `struct enetc_si`, `struct enetc_ndev_priv`, `struct enetc_int_vector`, offload enums `ENETC_F_*`, helper inlines for ring indexing and RX BD access, and many exported function prototypes.
- Dependencies: broad kernel networking headers, NTMP, phylink, DIM, XDP, plus `enetc_hw.h` and `enetc4_hw.h`.
- Integration role: foundational header tying together core datapath, control ring, QoS, ethtool, timestamp, and PCI-facing code. Most ENETC source files depend on this layout.
- Risks: cacheline-sensitive structures and bitfields make layout changes dangerous. `union` use in software descriptors and SI state requires strict discipline about which members are valid in each mode. Feature presence depends partly on Kconfig and partly on runtime `hw_features`.
- Study notes: understand this file before `enetc.c`; it defines nearly all important invariants and ownership models.
