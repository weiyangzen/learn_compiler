# Research: sources/bpf-next/drivers/scsi/ibmvscsi/ibmvfc.c

Source group: `group-003208-980029a5448a`
Grouped report: `Docs/researches/groups/group-003208-980029a5448a_research.md`

## `sources/bpf-next/drivers/scsi/ibmvscsi/ibmvfc.c`
Purpose: main Linux SCSI/FC driver implementation for IBM Power Virtual Fibre Channel on `vio`. It owns adapter bring-up, CRQ/sub-CRQ transport, NPIV login/logout, target discovery/login state machines, SCSI command submission/completion, error handling, BSG passthrough, sysfs exposure, and module lifecycle.

- Important symbols/configuration:
  - Module params tune queueing, timeouts, discovery parallelism, logging, max targets/LUNs, and multiqueue/channels: `mq_enabled`, `nr_scsi_hw_queues`, `nr_scsi_channels`, `init_timeout`, `default_timeout`, `max_requests`, `scsi_qdepth`, `disc_threads`, `log_level`.
  - `cmd_status[]` is the central status/error translation table from VIOS/FC status to SCSI `DID_*`, retry policy, and logging policy.
  - Host/target state machines are driven by `ibmvfc_set_host_action()`, `ibmvfc_set_host_state()`, `ibmvfc_set_tgt_action()`, the worker thread `ibmvfc_work()`, and per-target `job_step` callbacks.
  - Event transport is built around `ibmvfc_event`, `ibmvfc_queue`, `ibmvfc_send_event()`, `ibmvfc_handle_crq()`, `ibmvfc_handle_scrq()`, and DMA-backed IU storage/event pools.
  - Command fast path is `ibmvfc_queuecommand()` -> `ibmvfc_init_vfc_cmd()` -> `ibmvfc_map_sg_data()` -> `ibmvfc_send_event()` -> `ibmvfc_scsi_done()`.
  - Initialization path is CRQ init -> `ibmvfc_npiv_login()` -> optional `ibmvfc_channel_enquiry()`/`ibmvfc_channel_setup()` -> `ibmvfc_discover_targets()` -> target login/query/add-rport work.
  - Error recovery spans `ibmvfc_cancel_all*()`, `ibmvfc_abort_task_set()`, `ibmvfc_reset_device()`, `ibmvfc_reset_host()`, and CRQ reset/reenable helpers.

- Dependencies:
  - Kernel subsystems: `vio`/PAPR hypercalls (`plpar_hcall*`, `H_REG_CRQ`, `H_SEND_CRQ`, `H_REG_SUB_CRQ`), SCSI midlayer, FC transport, BSG, DMA APIs, IRQ/tasklet/kthread/workqueue/timer primitives, OF partition properties.
  - Internal ABI/types come from [`ibmvfc.h`](/home/sansha/Github/learn_compiler/sources/bpf-next/drivers/scsi/ibmvscsi/ibmvfc.h).

- Integration role:
  - Registers as a `vio_driver` (`ibmvfc_driver`), a `scsi_host_template` (`driver_template`), and an FC transport template (`ibmvfc_transport_functions`).
  - Exposes host metadata and tunables via sysfs (`partition_name`, `device_name`, `npiv_version`, `capabilities`, `log_level`, `nr_scsi_channels`).
  - Supports both single-queue CRQ and multiqueue sub-CRQ channelized I/O, with async CRQ handling and remote-port lifecycle tied into the FC transport.

- Risks:
  - Concurrency is dense: multiple locks (`host_lock`, queue `q_lock`, list `l_lock`), timers, tasklet context, IRQ context, worker thread, and FC transport callbacks all touch host/target/event state.
  - Event lifetime is fragile by design: `free`/`active` atomics, list membership, correlation-token pointer casting, and completion callbacks must stay consistent or `BUG_ON`/double-complete paths fire.
  - Reset/migration flows are intricate; `client_migrated`, `reinit`, `delay_init`, target delete/move-login states, and channel reenabling create many edge transitions.
  - BSG passthrough assumes single-segment request/reply payloads and serializes with `passthru_mutex`.
  - Several sysfs stores use `simple_strtoul()` with minimal validation and can trigger disruptive actions like hard reset.
  - Error handling intentionally treats some transport failures as retry/requeue; studying actual outcomes requires following `cmd_status[]` plus caller-specific fallback logic.

- Study notes:
  - Start with `ibmvfc_probe()` and `ibmvfc_module_init()` to understand object creation and registration.
  - Then read the host work state machine in `ibmvfc_do_work()` and the target mini-state machines (`ibmvfc_tgt_send_plogi`, `ibmvfc_tgt_send_prli`, `ibmvfc_tgt_query_target`, `ibmvfc_tgt_adisc`, implicit logout/move login).
  - For I/O behavior, focus on `ibmvfc_queuecommand()`, `ibmvfc_send_event()`, `ibmvfc_handle_crq()/ibmvfc_tasklet()`, and `ibmvfc_scsi_done()`.
  - For recovery behavior, compare device reset/abort helpers with `ibmvfc_link_down()`, `ibmvfc_reset_crq()`, and `ibmvfc_reenable_crq_queue()`.
