# Research: sources/bpf-next/drivers/scsi/smartpqi/smartpqi_sis.c

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/smartpqi/smartpqi_sis.c`
- Purpose: legacy SIS mailbox/doorbell control path for SmartPQI controllers, covering controller readiness polling, synchronous SIS commands, PQI capability discovery, base-structure initialization, interrupt-mode doorbells, shutdown/reset/kdump signaling, and firmware triage/controller logging waits.
- Important symbols/deps: `sis_send_sync_cmd`, `sis_get_ctrl_properties`, `sis_get_pqi_capabilities`, `sis_init_base_struct_addr`, `sis_set_doorbell_bit`, `sis_wait_for_ctrl_ready*`, and `sis_verify_structures`; depends on MMIO register block fields under `ctrl_info->registers`, DMA mapping for `struct sis_base_struct`, and compile-time layout validation with `BUILD_BUG_ON`.
- Risks/study notes: polling paths block with sleep loops and long timeouts by design; `sis_send_sync_cmd()` masks interrupts but does not visibly restore them here, so interrupt reenable is handled elsewhere; all firmware protocol fields are ABI-sensitive, and `sis_verify_structures()` is the main visible safeguard.
