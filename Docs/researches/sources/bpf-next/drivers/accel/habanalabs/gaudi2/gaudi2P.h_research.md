# Research: sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2P.h

Source group: `group-000984-5a02df836762`
Grouped report: `Docs/researches/groups/group-000984-5a02df836762_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2P.h`
- Purpose: private Gaudi2 driver header that defines ASIC-wide topology, queue counts, memory map constants, engine/interrupt enums, reserved synchronization objects, and the `gaudi2_device` per-ASIC state carried behind `hl_device->asic_specific`.
- Important symbols/config:
  - Firmware and timeout constants: `GAUDI2_LINUX_FW_FILE`, `GAUDI2_BOOT_FIT_FILE`, `GAUDI2_CPU_TIMEOUT_USEC`, preboot/boot-fit/CoreSight timeouts.
  - Queue/accounting layout: `NUMBER_OF_*_QUEUES`, `NUMBER_OF_HW_QUEUES`, `NUMBER_OF_QUEUES`, `GAUDI2_MAX_PENDING_CS`, `GAUDI2_NUM_TESTED_QS`.
  - Address-space layout: CPU FW/PMMU/HMMU/EDMA sizes, host VA windows (`VA_HOST_SPACE_*`), HBM virtual end, `DMA_MAX_TRANSFER_SIZE`.
  - Hardware capability bitfields: `HW_CAP_*`, grouped masks/shifts for DMMU/EDMA/MME/ROT/HBM scrambler/decoders/TPCs/NICs.
  - Core enums used across the driver: DMA/ROT/MME/TPC/DEC/HBM/EDMA IDs, MSI-X numbering in `enum gaudi2_irq_num`, block typing in `enum gaudi2_block_types`.
- Dependencies: pulls in user ABI (`habanalabs_accel.h`), common driver state (`../common/habanalabs.h`), boot interface, and Gaudi2-specific generated/public headers (`gaudi2.h`, packets, FW IF, async events). Many macros depend on generated register symbols like `mmDCORE0_*`.
- Integration role: this is the shared contract for other Gaudi2 C files. `gaudi2_coresight.c` relies on `CORESIGHT_TIMEOUT_USEC`, `HW_CAP_PMMU`, `HBM_ID_SIZE`, `DEC_ID_SIZE`, `TPC_ID_SIZE`, `EDMA_ID_SIZE`, and the `gaudi2_device` capability bitmap fields.
- Risks:
  - Many counts are manually mirrored against hardware topology; mismatches would corrupt array indexing or MSI-X assumptions.
  - Capability masks and shifts are hand-packed; errors here would silently misreport engine availability.
  - Some structures are intentionally partial in this subset: `gaudi2_device` comments mention fields like NIC/core-info/aux ops/hbm_cfg, but the visible struct only contains queue test and event-related fields, so other definitions must live elsewhere.
- Study notes: track how enum ordering is used as an ABI-internal index. Several later tables assume these enums are dense and stable.
