# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rpm.h

Source group: `group-002536-3af5a3582ba9`
Grouped report: `Docs/researches/groups/group-002536-3af5a3582ba9_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rpm.h`
- Purpose: RPM/RPM2 register definitions, device IDs, and exported function prototypes for the MAC backend.
- Important symbols/configuration: CSR offsets for command/config, pause/PFC registers, stat/FEC capture registers, RPM2-specific overrides, and PCI IDs distinguishing CN10K RPM vs CN10KB RPM2. `RPM_PFC_CLASS_MASK`, `RPM_TX_EN`, `RPM_RX_EN`, and PTP-related bits (`RPMX_RX_TS_PREPEND`, `RPMX_TX_PTP_1S_SUPPORT`, `RPMX_ONESTEP_ENABLE`) are central to behavior in `rpm.c`.
- Dependencies/integration: included by MAC/CGX code; prototypes match the function pointers embedded into `struct mac_ops`.
- Risks: duplicated macro names/definitions appear in the header (`RPMX_MTI_STAT_DATA_HI_CDC`, some pause-related macros), which is harmless if identical but easy to drift during maintenance. Register correctness is ABI-critical because all of `rpm.c` is MMIO-driven.
- Study notes: use this file alongside `rpm.c`; it is effectively the hardware contract for CN10K RPM access.
