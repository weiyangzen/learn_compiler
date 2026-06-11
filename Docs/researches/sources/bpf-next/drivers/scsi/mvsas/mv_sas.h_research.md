# Research: sources/bpf-next/drivers/scsi/mvsas/mv_sas.h

Source group: `group-003246-f7d2ddc58b43`
Grouped report: `Docs/researches/groups/group-003246-f7d2ddc58b43_research.md`

## `sources/bpf-next/drivers/scsi/mvsas/mv_sas.h`
- Purpose: shared types, constants, and chip-dispatch ABI for the `mvsas` driver family.
- Important symbols/configuration:
  - Driver identity and debug: `DRV_NAME`, `DRV_VERSION`, `mv_printk`, `mv_dprintk`.
  - Hardware abstraction: `struct mvs_dispatch` defines all per-chip operations, including register access, PRD generation, PHY control, interrupt control, and optional GPIO/SPI helpers.
  - Topology/runtime objects: `struct mvs_info` (controller instance), `mvs_phy`, `mvs_port`, `mvs_device`, `mvs_slot_info`, `mvs_prv_info`.
  - DMA/ring helpers: `MVS_CHIP_SLOT_SZ`, `MVS_RX_FISL_SZ`, FIS accessor macros like `SATA_RECEIVED_D2H_FIS`.
  - Firmware/NVRAM-facing layout: `struct hba_info_page`, `phy_tuning`, `ffe_control`.
- Dependencies:
  - Pulls in kernel DMA/PCI/interrupt headers and SCSI/libsas interfaces.
  - Depends on `mv_defs.h` for controller register/bit definitions and limits such as `MVS_MAX_PHYS`, `MVS_MAX_DEVICES`.
- Integration role: this header is the contract between generic `mv_sas.c` logic and chip-specific implementations (`mvs_64xx_dispatch`, `mvs_94xx_dispatch`), and also defines the in-memory structures shared across interrupt, discovery, and I/O code.
- Risks:
  - `struct mvs_info` ends with flexible-array `slot_info[]`; allocation sizing must exactly match `MVS_CHIP_SLOT_SZ`.
  - Many macros depend on an in-scope `mvi`; they are convenient but easy to misuse outside expected contexts.
  - `struct mvs_dispatch` is wide and version-sensitive; missing function pointers or inconsistent semantics would break the generic layer subtly.
- Study notes:
  - Read this first when mapping fields touched in `mv_sas.c`.
  - Pay attention to which fields are controller-global (`mvs_info`) vs per-device (`mvs_device`) vs per-request (`mvs_slot_info`).
