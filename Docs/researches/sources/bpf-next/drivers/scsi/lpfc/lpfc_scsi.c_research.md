# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_scsi.c

Source group: `group-003229-d24e8b71d358`
Grouped report: `Docs/researches/groups/group-003229-d24e8b71d358_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_scsi.c`
Purpose: main SCSI/FCP datapath for the lpfc Fibre Channel HBA driver. This file bridges Linux SCSI midlayer requests into FCP command/WQE/IOCB submissions, manages DMA/SG setup for SLI3 and SLI4 hardware, handles completions and error recovery, and owns task-management/reset/OAS/VMID/CMF related SCSI-side control flow.

Important symbols and configuration:
- Transport entrypoints: `lpfc_queuecommand`, `lpfc_abort_handler`, `lpfc_device_reset_handler`, `lpfc_target_reset_handler`, `lpfc_host_reset_handler`, plus `lpfc_sdev_init/configure/destroy`.
- Hardware dispatch table: `lpfc_scsi_api_table_setup` installs per-generation function pointers for SLI3 vs SLI4 (`lpfc_scsi_prep_dma_buf_*`, `lpfc_bg_scsi_prep_dma_buf_*`, `lpfc_get/release_scsi_buf_*`, `lpfc_scsi_prep_task_mgmt_cmd_*`).
- Buffer lifecycle: `lpfc_new_scsi_buf_s3`, `lpfc_get_scsi_buf_*`, `lpfc_release_scsi_buf_*`, `lpfc_scsi_unprep_dma_buf`.
- DMA/build paths:
  - Normal I/O: `lpfc_scsi_prep_dma_buf_s3/s4`, `lpfc_scsi_prep_cmnd_buf_s3/s4`, `lpfc_scsi_prep_cmnd`.
  - DIF/BlockGuard: `lpfc_prot_group_type`, `lpfc_sc_to_bg_opcodes`, `lpfc_bg_setup_bpl*`, `lpfc_bg_setup_sgl*`, `lpfc_bg_scsi_prep_dma_buf_s3/s4`, `lpfc_parse_bg_err`, `lpfc_calc_bg_err`.
- Completion/error paths: `lpfc_fcp_io_cmd_wqe_cmpl`, `lpfc_scsi_cmd_iocb_cmpl`, `lpfc_handle_fcp_err`, `lpfc_send_scsi_error_event`.
- Queue/backpressure: `lpfc_rampdown_queue_depth`, `lpfc_ramp_down_queue_handler`, `lpfc_block_requests`, `lpfc_unblock_requests`, `lpfc_update_cmf_cmd/cmpl`.
- Extra feature hooks: VMID tagging via `lpfc_is_command_vm_io` and `lpfc_vmid_get_appid`; OAS/LUN metadata via `lpfc_create/delete_device_data`, `lpfc_enable/disable_oas_lun`, `lpfc_find_next_oas_lun`.

Dependencies and integration role:
- Heavy kernel coupling: PCI/DMA APIs, SCSI midlayer, FC transport, blk-cgroup appid support, timer/workqueue/list/locking primitives, T10 PI CRC helpers.
- Driver-local integration: relies on `lpfc_hba`, `lpfc_vport`, `lpfc_nodelist`, SLI queue/ring abstractions, hardware bitfield helpers, worker thread/event infrastructure, and IOCB/WQE templates defined elsewhere.
- Exposes three `scsi_host_template`s:
  - `lpfc_template` for normal physical ports.
  - `lpfc_vport_template` for NPIV/vports with narrower EH support.
  - `lpfc_template_nvme` as a SCSI-disabled template for NVMe-oriented hosts.

Risks and notable behavior:
- Concurrency is central: many paths coordinate `hbalock`, per-buffer `buf_lock`, queue locks, waitqueues, and asynchronous completions; abort/completion races are explicitly handled.
- DMA/SGL layout logic is intricate, especially SLI4 extended/linked SGL (`LSP`) handling and BlockGuard protection-group splitting across 4K boundaries.
- Error semantics are subtle: transport busy vs host busy vs direct `scsi_done`, residual/underrun handling, and synthetic sense data for BlockGuard failures can materially affect upper layers.
- Resource pressure changes runtime behavior: empty IO buffer pools trigger queue-depth rampdown and `SCSI_MLQUEUE_HOST_BUSY`.
- OAS and VMID paths depend on optional config and per-device metadata stored in `sdev->hostdata`; misreading that split is easy because `cfg_fof` changes hostdata interpretation.

Study notes:
- Read in this order: `lpfc_queuecommand` -> `lpfc_scsi_prep_cmnd` -> `lpfc_scsi_prep_dma_buf_*`/`lpfc_bg_*` -> `lpfc_sli_issue_fcp_io` callsite -> completion handlers.
- Treat SLI3 and SLI4 as parallel implementations sharing policy but differing in descriptor format: IOCB/BPL/BDE vs WQE/SGL/SGE.
- The BlockGuard code is a subsystem inside this file; focus first on `lpfc_prot_group_type`, opcode selection, and adjusted `fcpDl`, then on the BPL/SGL builders.
- Task management uses separate command construction and synchronous issue/wait flow (`lpfc_send_taskmgmt`), distinct from normal queued I/O.
