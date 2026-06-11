# Research: sources/bpf-next/drivers/scsi/megaraid/megaraid_sas_fusion.c

Source group: `group-003234-2ca2f2b6edd4`
Grouped report: `Docs/researches/groups/group-003234-2ca2f2b6edd4_research.md`

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_sas_fusion.c`

- Purpose: main Fusion-controller implementation. It owns firmware initialization, DMA resource allocation, SCSI/MFI request construction, interrupt/reply processing, task management, crash-dump handling, and adapter reset/OCR.
- Important symbols/config:
  - Initialization/allocation: `megasas_fusion_update_can_queue()`, `megasas_configure_queue_sizes()`, `megasas_alloc_cmds_fusion()`, `megasas_alloc_request_fusion()`, `megasas_alloc_reply_fusion()`, `megasas_alloc_rdpq_fusion()`, `megasas_ioc_init_fusion()`, `megasas_init_adapter_fusion()`.
  - RAID-map sync: `megasas_get_map_info()`, `megasas_sync_map_info()`, `megasas_sync_pd_seq_num()`.
  - I/O build path: `megasas_make_sgl()`, `megasas_make_prp_nvme()`, `megasas_set_pd_lba()`, `megasas_build_ldio_fusion()`, `megasas_build_syspd_fusion()`, `megasas_build_io_fusion()`, `megasas_build_and_issue_cmd_fusion()`.
  - Completion/IRQ path: `complete_cmd_fusion()`, `megasas_isr_fusion()`, `megasas_irqpoll()`, `megasas_blk_mq_poll()`.
  - Recovery path: `megasas_wait_for_outstanding_fusion()`, `megasas_reset_fusion()`, `megasas_refire_mgmt_cmd()`, `megasas_fusion_crash_dump()`.
  - Task management: `megasas_issue_tm()`, `megasas_task_abort_fusion()`, `megasas_reset_target_fusion()`.
- Dependencies visible here:
  - Linux PCI/DMA/scsi/blk-mq/workqueue/irq_poll primitives.
  - Protocol and memory-layout definitions from `megaraid_sas_fusion.h`.
  - Cross-file helpers such as `MR_BuildRaidContext()`, `MR_ValidateMapInfo()`, `megasas_complete_cmd()`, `megasas_get_cmd()`, `megasas_get_ctrl_info()`, `megasas_setup_jbod_map()`.
- Integration role:
  - This is the concrete backend behind `megasas_instance_template_fusion`; probe/reset/interrupt and I/O submission all route through here.
  - Bridges kernel SCSI commands to firmware request descriptors and RAID/MPI messages.
  - Coordinates cached controller topology, per-command DMA buffers, and firmware/driver state machines.
- Risks:
  - DMA allocations must satisfy same-4GB constraints for several buffers; fallback alignment logic is subtle and hardware-specific.
  - Multiple feature forks by adapter generation (`INVADER`, `AERO`, `VENTURA`, SR-IOV) make control flow fragmented.
  - Reply processing mixes IRQ, irq_poll, polling, and reset-time draining; counter balance (`fw_outstanding`, `ldio_outstanding`, per-device busy counts) must remain exact.
  - NVMe PRP building is page-boundary-sensitive and easy to break.
  - Reset/OCR code reuses and refires in-flight management commands; mistakes here can strand commands or double-complete them.
- Study notes:
  - Best reading order: adapter init/allocation -> I/O build path -> completion path -> OCR/reset path.
  - Distinguish command classes clearly: LD fast-path, LD firmware-path, system-PD I/O, and MFI passthrough all share infrastructure but differ in descriptor flags and `Function`.
  - `complete_cmd_fusion()` is the central completion dispatcher; most runtime behavior converges there.
