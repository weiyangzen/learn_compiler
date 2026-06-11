# Research: sources/bpf-next/drivers/scsi/mvumi.c

Source group: `group-003246-f7d2ddc58b43`
Grouped report: `Docs/researches/groups/group-003246-f7d2ddc58b43_research.md`

## `sources/bpf-next/drivers/scsi/mvumi.c`
- Purpose: full PCI/SCSI driver for Marvell UMI controllers (`MV9143`, `MV9580`). It performs firmware handshake, queue/ring setup, SCSI command submission/completion, internal command execution, event handling, hotplug scanning, reset, and PM.
- Important symbols:
  - Resource/tag management: `tag_*`, `mvumi_alloc_mem_resource`, `mvumi_init_data`, `mvumi_alloc_cmds`.
  - Firmware bring-up: `mvumi_wait_for_fw`, `mvumi_handshake`, `mvumi_check_handshake`, `mvumi_start`, `mvumi_init_fw`.
  - Queue engine: `mvumi_send_command`, `mvumi_fire_cmd`, inbound/outbound list helpers, `mvumi_receive_ob_list_entry`, `mvumi_handle_clob`.
  - SCSI path: `mvumi_build_frame`, `mvumi_queue_command`, `mvumi_complete_cmd`, `mvumi_timed_out`.
  - Internal/admin path: `mvumi_create_internal_cmd`, `mvumi_issue_blocked_cmd`, `mvumi_flush_cache`, `mvumi_get_event`.
  - Discovery/hotplug: `mvumi_probe_devices`, `mvumi_rescan_bus`, `mvumi_handle_hotplug`, `mvumi_launch_events`.
- Dependencies:
  - Uses PCI MMIO/BAR mapping, coherent DMA for handshake and queue memory, Linux SCSI midlayer, scatter-gather DMA APIs, IRQs, kthreads, workqueues, PM hooks.
  - Hardware differences are hidden behind `struct mvumi_instance_template` and register layouts filled by `mvumi_cfg_hw_reg`.
- Integration role: it is both transport and control plane. The driver owns the FW handshake protocol, allocates and publishes communication lists to firmware, translates `scsi_cmnd` into Marvell message frames, and reflects firmware events into SCSI device add/remove operations.
- Risks:
  - Handshake/state machine is central and fragile; errors in page sequencing, checksum, or ring-address publication leave firmware unusable.
  - Completion validation is defensive but complex: request ID/tag mismatches, stale outbound entries, and `fw_outstanding` accounting are failure-prone areas.
  - Timeout recovery manually tears down tag ownership and queue membership; races with late completions need scrutiny.
  - Suspend/resume looks asymmetric: resume remaps and restarts firmware, but the visible code does not rebuild all host-side runtime state from scratch.
  - Device discovery is split between event-driven updates and a rescan thread; list ownership (`mhba_dev_list`, `shost_dev_list`) is worth tracing carefully.
- Study notes:
  - Start with `mvumi_init_fw`/`mvumi_handshake`, then follow `mvumi_queue_command` -> `mvumi_fire_cmd` -> ISR -> `mvumi_handle_clob`.
  - Compare `MV9143` and `MV9580` paths in `mvumi_cfg_hw_reg`, `check_ib_list`, `check_ob_list`, and reset handling.
