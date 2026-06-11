# Research: sources/bpf-next/drivers/scsi/hisi_sas/hisi_sas.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/hisi_sas/hisi_sas.h`
Purpose: master internal header for the HiSilicon SAS stack, defining HBA-wide limits, DMA memory layouts, device/slot/queue/phy structures, debugfs state, and the low-level hardware-ops vtable. Important symbols/config: queue/device limits, reserved IPTT space, protection/DIF masks, core structs (`hisi_hba`, `hisi_sas_phy`, `hisi_sas_device`, `hisi_sas_slot`), DMA-layout helper macros (`hisi_sas_*_addr_*`), hardware callback table `struct hisi_sas_hw`, and many exported core APIs. Dependencies/integration: couples the shared core to libsas, libata, blk-mq, ACPI/DT/platform/PCI, debugfs, and generation-specific hardware backends. Risks/study notes: many struct layouts are firmware/DMA-visible and must remain stable/aligned; `hisi_hba` is large and central, so understanding ownership of locks (`lock`, `sem`, per-DQ/per-device/per-phy locks) is key before modifying behavior.
