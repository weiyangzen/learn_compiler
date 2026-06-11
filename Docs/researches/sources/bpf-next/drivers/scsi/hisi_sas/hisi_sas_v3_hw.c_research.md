# Research: sources/bpf-next/drivers/scsi/hisi_sas/hisi_sas_v3_hw.c

Source group: `group-003206-3e64bb17fdb2`
Grouped report: `Docs/researches/groups/group-003206-3e64bb17fdb2_research.md`

## `sources/bpf-next/drivers/scsi/hisi_sas/hisi_sas_v3_hw.c`
- Purpose: hardware-specific PCI driver backend for the Hisilicon SAS v3 controller. It defines MMIO register layout, queue/ITCT/IOST programming, SSP/SMP/ATA command building, interrupt handling, reset/PM flows, and extensive debugfs/BIST support.
- Important symbols/configuration:
  - Register/bitfield macros dominate the file and encode the device ABI: global regs, per-PHY regs, AXI/RAS regs, DMA queue headers, completion headers, and ITCT layout.
  - Module params: `intr_conv` toggles interrupt convergence, `prot_mask` overrides host DIF/DIX protection capability exposure, `experimental_iopoll_q_cnt` reserves completion queues for poll mode.
  - Core HW hooks are published through `static const struct hisi_sas_hw hisi_sas_v3_hw`; SCSI integration is through `sht_v3_hw`; PCI binding is `sas_v3_pci_driver`.
  - Visible per-command wire formats: `hisi_sas_protect_iu_v3_hw`, `hisi_sas_complete_v3_hdr`, `hisi_sas_err_record_v3`.
- Dependencies and integration role:
  - Sits below libsas/SCSI midlayer and above PCI/MMIO/ACPI. It calls many shared helpers from `hisi_sas.h` and the SAS/SCSI core: device discovery, slot lifecycle, SATA completion, task abort, runtime PM, blk-mq queue mapping, and host registration.
  - ACPI is part of reset/init: `_RST` is required for hardware reset, and a DSM GUID is invoked for error-handling-related firmware coordination.
  - Probe path is: PCI enable/map/DMA setup -> `hisi_sas_shost_alloc_pci()` -> IRQ vector allocation -> `scsi_add_host()`/`sas_register_ha()` -> `hw_init_v3_hw()`/`interrupt_init_v3_hw()` -> scan/debugfs/PM enable.
- Key execution paths:
  - Init/programming: `init_reg_v3_hw()` sets queue DMA addresses, PHY defaults, interrupt masks, RAS/LED registers, and revision-specific tuning.
  - I/O preparation: `prep_ssp_v3_hw()`, `prep_smp_v3_hw()`, `prep_ata_v3_hw()`, `prep_abort_v3_hw()` build hardware headers and scatter-gather tables.
  - Submission/completion: `start_delivery_v3_hw()` advances DQ write pointers; `complete_v3_hw()` drains CQ entries and dispatches to `slot_complete_v3_hw()`.
  - Error handling: PHY/channel interrupts, fatal AXI/ECC interrupts, `soft_reset_v3_hw()`, FLR handlers, and suspend/resume helpers.
- Risks:
  - Heavy use of hard-coded magic register values and revision checks (`pdev->revision < 0x30`, `== 0x20`, `< 0x21`) makes behavior highly silicon-specific and fragile.
  - Reset and ITCT-clear completion are interrupt-coupled: `clear_itct_v3_hw()` waits on completion signaled from `fatal_axi_int_v3_hw()`, so masking/ordering bugs could deadlock cleanup.
  - Completion/error handling mixes transport-specific interpretation, abort escalation, and task finalization; races with abort, reset, or port removal are explicitly guarded but still complex.
  - Debugfs snapshot/BIST/FIFO paths can stop PHYs, block requests, or alter SERDES settings; they are powerful but operationally risky.
- Study notes:
  - Read in layers: `hisi_sas_v3_probe()` -> `hw_init_v3_hw()`/`init_reg_v3_hw()` -> command prep functions -> `complete_v3_hw()`/`slot_complete_v3_hw()` -> fatal IRQ/reset/PM paths.
  - The register macros are the real hardware contract; the rest of the file is mostly structured around programming those fields correctly.
  - For NCQ/SATA error behavior, focus on `is_ncq_err_v3_hw()`, `slot_err_v3_hw()`, and the special disk-error branch in `complete_v3_hw()`.
