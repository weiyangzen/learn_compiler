# Research: sources/bpf-next/drivers/net/ethernet/broadcom/genet/bcmgenet.h

Source group: `group-002418-06c08590ed7e`
Grouped report: `Docs/researches/groups/group-002418-06c08590ed7e_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/genet/bcmgenet.h`
- Purpose: shared hardware definition header for GENET drivers. It describes register offsets/bitfields, DMA descriptor layout, statistics structures, ring/private state, runtime feature flags, and inline MMIO accessors.
- Important symbols/configuration: `TOTAL_DESC`, `GENET_MAX_MQ_CNT`, `ENET_MAX_MTU_SIZE`, and descriptor field offsets define core buffer geometry; `struct status_64` is the RX/TX status block ABI consumed by the data path; `struct bcmgenet_hw_params` captures per-version register/queue topology; `struct bcmgenet_priv` is the driver state anchor shared across all source files.
- Dependency surface: includes netdev, clk, PHY, DIM, ethtool, VLAN, and `../unimac.h`; declares cross-file entry points for MII, WoL, PHY power, and EEE support.
- Integration role: this file is the contract between `bcmgenet.c`, `bcmgenet_wol.c`, and `bcmmii.c`. Generated `GENET_IO_MACRO()` accessors are especially important because many call sites assume these helpers encode the required endianness and base-offset rules.
- Risks: many counters and register groups are layout-sensitive; comments note that hardware counter ordering must stay aligned with structure/member ordering; `GENET_IO_MACRO(hfb, priv->hw_params->hfb_offset)` and similar helpers depend on runtime-selected offsets, so stale `hw_params` would corrupt accesses.
- Study notes: read `struct bcmgenet_priv`, `struct bcmgenet_{tx,rx}_ring`, `struct bcmgenet_hw_params`, and DMA/status bit definitions first; they explain most of the assumptions used in the main driver.
