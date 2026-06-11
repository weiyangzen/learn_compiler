# Research: sources/bpf-next/drivers/scsi/qedi/qedi_main.c

Source group: `group-003256-f5123d751297`
Grouped report: `Docs/researches/groups/group-003256-f5123d751297_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_main.c`
- Purpose: module/PCI entrypoint and hardware/runtime scaffolding for `qedi`. It initializes QED common/iSCSI services, allocates DMA queues, manages interrupts and per-CPU completion threads, exposes UIO/boot info, and owns device recovery/remove flows.
- Important symbols:
  - Module params: `qedi_qed_debug`, `qedi_fw_debug`, `qedi_dbg_log`, `qedi_io_tracing`, `qedi_ll2_buf_size`, `qedi_flags_override`.
  - `qedi_cb_ops` and `qedi_iscsi_event_cb()` connect firmware events to link/recovery/error handling.
  - Queue/memory setup: `qedi_set_iscsi_pf_param`, `qedi_alloc_global_queues`, `qedi_alloc_bdq`, `qedi_alloc_sq`, `qedi_setup_cid_que`, `qedi_cm_alloc_mem`, `qedi_alloc_itt`.
  - Interrupt/completion path: `qedi_prepare_fp`, `qedi_setup_int`, `qedi_msix_handler`, `qedi_process_completions`, per-CPU `qedi_percpu_io_thread`.
  - LL2/UIO path: `qedi_alloc_uio_rings`, `qedi_init_uio`, `qedi_ll2_rx`, `qedi_ll2_process_skb`, `qedi_data_avail` counterpart in `qedi_iscsi.c`.
  - Lifecycle: `__qedi_probe`, `__qedi_remove`, `qedi_recovery_handler`, `qedi_shutdown`, `qedi_init`, `qedi_cleanup`.
  - Boot/NVM helpers: `qedi_get_nvram_block`, `qedi_setup_boot_info`, sysfs/ibft-style readers.
- Dependencies/integration:
  - Central dependency hub: consumes `qedi_iscsi_transport`, `qedi_host_template`, QED common/LL2/iSCSI ops, CPU hotplug APIs, UIO, iscsi boot sysfs, and PCI error recovery.
  - Exports helpers used by `qedi_iscsi.c`, notably connection recovery, send-queue alloc/free, ITT allocation/lookup, and local port ID management.
- Risks:
  - `qedi_get_cmd_from_tid()` dereferences `cmd->task_id` without a visible null check after fetching `qedi->itt_map[tid].p_cmd`; a stale or empty map entry would fault.
  - `qedi_queue_cqe()` indexes `qedi->cid_que.conn_cid_tbl[iscsi_cid]` directly, with no local bounds validation against `max_active_conns`.
  - `qedi_find_boot_info()` assumes `qedi_conn->ep` is valid for scanned online sessions.
  - Several queue-size calculations use “add `QEDI_PAGE_SIZE - 1`” rather than explicit `ALIGN()`, so the intent is round-up but the representation is less obvious and easy to misuse.
  - Recovery tears the device down and reprobes in place; any state not rebuilt from firmware/core structures must be carefully reinitialized.
- Study notes:
  - Read probe in phases: host allocation, QED probe, PF params/global DMA, slowpath, interrupts, LL2, iSCSI start, then Linux-facing registration/UIO/boot info.
  - The completion model is split: MSI-X handler only harvests CQEs into per-CPU work lists; actual CQE processing runs in kernel threads.
