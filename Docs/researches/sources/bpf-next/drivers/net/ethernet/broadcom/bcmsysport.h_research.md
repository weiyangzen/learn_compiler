# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bcmsysport.h

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bcmsysport.h`
- Register map and ABI header for System Port: descriptor layout, TX/RX status blocks, offsets/bitfields for TOPCTRL/INTRL2/RXCHK/RBUF/UMAC/GIB/RDMA/TDMA, hardware counter structs, driver-private structs, and MMIO accessor macros.
- Key configuration objects are `struct bcm_sysport_priv`, `struct bcm_sysport_tx_ring`, `struct bcm_sysport_cb`, `struct bcm_sysport_mib`, the ethtool stat descriptors/macros (`STAT_*`), and fixed limits like `TDMA_NUM_RINGS`, `RX_BUF_LENGTH`, `SP_NUM_HW_RX_DESC_WORDS`, and `RXCHK_BRCM_TAG_MAX`.
- It depends on kernel networking types, DIM, VLAN helpers, DSA constants, and `unimac.h`. Integration-wise it is the shared contract that lets `bcmsysport.c` encode descriptors, interpret counters, and access MMIO consistently across full and Lite variants.
- Risks/study notes: many bit positions collide or shift on Lite hardware, so helpers like `tdma_control_bit()` are mandatory; statistics structures must stay layout-synchronized with hardware and with `bcm_sysport_gstrings_stats`; some comments signal non-obvious quirks, especially RDMA offset skew and dual-use RBUF bits.
