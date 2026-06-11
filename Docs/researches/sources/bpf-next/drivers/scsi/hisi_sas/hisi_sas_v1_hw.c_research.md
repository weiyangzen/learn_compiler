# Research: sources/bpf-next/drivers/scsi/hisi_sas/hisi_sas_v1_hw.c

Source group: `group-003205-16073d6bcf4d`
Grouped report: `Docs/researches/groups/group-003205-16073d6bcf4d_research.md`

## `sources/bpf-next/drivers/scsi/hisi_sas/hisi_sas_v1_hw.c`
- Purpose: hardware backend for the HiSilicon SAS v1 controller. It defines v1 register layout, DMA/completion/ITCT formats, PHY and queue setup, interrupt handlers, and exports a `struct hisi_sas_hw` used by `hisi_sas_probe()` plus a `platform_driver`.
- Important symbols/configuration: large register/mask block for global, PHY, queue, ECC, and error-record registers; v1-specific DMA header layouts (`CMD_HDR_*`, `CMPLT_HDR_*`, `ITCT_HDR_*`); `struct hisi_sas_complete_v1_hdr` and `struct hisi_sas_err_record_v1`; `sht_v1_hw` and `hisi_sas_v1_hw` wire this implementation into libsas/scsi host operations.
- Dependencies: relies on common core types/helpers from `hisi_sas.h` (`hisi_hba`, slot/device helpers, queue memory accessors, PHY event helpers), Linux MMIO (`readl/writel`), timers, work/locking, libsas task structures, ACPI `_RST`, `regmap`, and platform IRQ registration.
- Integration role: `hw_init_v1_hw()` performs reset plus register programming; `phys_init_v1_hw()` defers PHY bring-up via timer; `setup_itct_v1_hw()`, `prep_smp_v1_hw()`, `prep_ssp_v1_hw()`, and `start_delivery_v1_hw()` build and submit hardware work; completion/interrupt paths translate hardware completion and error records back into libsas task status.
- Behavior boundaries: SSP and SMP are implemented; SATA/STP paths are explicitly unsupported in both normal completion and error handling. Fatal ECC/AXI handlers call `panic()`, so certain hardware faults intentionally bring down the kernel.
- Risks/study notes: heavy use of hard-coded magic register values suggests vendor tuning rather than self-describing policy; reset/disable flows poll DMA/AXI idle state and can fail with `-EIO`; abnormal interrupt code checks `CHL_INT0_SL_PS_FAIL_OFF` instead of a mask, which is worth reviewing; good entry points for study are `init_reg_v1_hw()`, `slot_complete_v1_hw()`, and `interrupt_init_v1_hw()`.
