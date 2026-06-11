## `sources/bpf-next/drivers/scsi/libsas/sas_init.c`
Purpose: core libsas transport initialization and host-adapter lifecycle glue. It allocates task/event caches, registers/unregisters SAS host adapters, wires transport callbacks, manages suspend/resume, and exposes PHY control helpers to the SCSI transport layer.

Important symbols/configuration:
- `sas_task_cache`, `sas_event_cache`: slab caches created in `sas_class_init()`.
- `sas_alloc_task()`, `sas_alloc_slow_task()`, `sas_free_task()`: task object lifecycle; slow tasks add timer/completion state for blocking internal/TMF flows.
- `sas_hash_addr()`: 24-bit polynomial hash of an 8-byte SAS address, stored in `sas_ha->hashed_sas_addr`.
- `sas_register_ha()` / `sas_unregister_ha()`: initialize host locks/queues/lists, register phys and ports, allocate ordered workqueues `event_q` and `disco_q`, and tear them down with rollback labels.
- `sas_disable_events()`: clears `SAS_HA_REGISTERED` under `drain_mutex` and drains queued work.
- PHY operations: `sas_get_linkerrors()`, `sas_phy_enable()`, `sas_phy_reset()`, `sas_set_phy_speed()`, with local PHYs delegated to LLDD `lldd_control_phy()` and remote PHYs to SMP helpers.
- Resume/suspend: `sas_prep_resume_ha()`, `_sas_resume_ha()`, `sas_suspend_ha()`. Resume waits up to 25s for suspended phys, unblocks SCSI requests, drains deferred work, and injects expander broadcast events.
- Transport callback table `sft`: binds queue-based PHY reset/enable, setup/release, speed setting, link-error collection, and SMP handling.
- Sysfs attribute `dev_attr_phy_event_threshold`: runtime event burst threshold, clamped to `>= 32`.
- `sas_domain_attach_transport()`: attaches SAS transport template and installs LLDD domain callbacks.

Dependencies:
- SCSI transport/core: `scsi_transport_sas`, `Scsi_Host`, `sas_phy`, `sas_rphy`.
- Internal libsas helpers from `sas_internal.h` / `scsi_sas_internal.h`: phys/ports registration, draining, event queueing, deferred work.
- libata hooks: `sas_ata_schedule_reset()`, `sas_ata_wait_eh()` for SATA-aware reset routing.
- PM runtime: queue-based PHY ops bracket work with `pm_runtime_get_sync()` / `put_sync()`.

Integration role:
- This is the central bridge between LLDD implementations and generic SAS transport behavior. LLDDs provide `sas_domain_function_template`; this file wraps them with transport-visible behavior, serialized workqueue execution, and lifecycle coordination.

Risks:
- `pm_runtime_get_sync()` return values are ignored in `queue_phy_reset()` / `queue_phy_enable()`.
- `sas_set_phy_speed()` mutates caller-provided `rates` in place while clamping.
- Event shutdown logic depends on LLDD supporting `lldd_control_phy`; otherwise bursty PHYs stop accepting new events with only a warning.
- Resume path races are explicitly tolerated, but correctness depends on later event processing and timeout handling.

Study notes:
- Read this together with `sas_phy.c` and `sas_port.c`: this file defines policy and queueing, those files implement event consequences.
- The local-vs-remote PHY split is important: local control uses LLDD hooks, remote control uses SMP topology traversal.

## `sources/bpf-next/drivers/scsi/libsas/sas_internal.h`
Purpose: internal libsas header declaring cross-file helpers, lightweight inline utilities, and compile-time SATA/SMP feature shims.

Important symbols/configuration:
- `TO_SAS_TASK` / `ASSIGN_SAS_TASK`: store active `sas_task *` in `scsi_cmnd->host_scribble`.
- `struct sas_phy_data`: per-transport PHY hostdata for queued reset/enable operations; contains `event_lock`, parameters/results, and two `sas_work` items.
- Function declarations cover discovery, device registration, SMP, task allocation, work draining, and ATA integration.
- Inline helpers:
  - address matching: `sas_phy_match_dev_addr()`, `sas_phy_match_port_addr()`, `sas_phy_addr_match()`.
  - failure handling: `sas_fail_probe()` logs and unregisters device.
  - `sas_fill_in_rphy()`: maps internal `domain_device` type/protocols into transport `sas_rphy`.
  - `sas_phy_set_target()`: updates transport PHY identify fields from attached device.
  - `sas_alloc_device()` / `sas_put_device()`: initialize and release `domain_device` with list heads, refcount, and `done_lock`.
- `CONFIG_SCSI_SAS_HOST_SMP` and `CONFIG_SCSI_SAS_ATA` gates:
  - missing SMP host support falls back to `bsg_job_done(..., -EINVAL, 0)`.
  - missing ATA support stubs many helpers and emits one-time notices when SATA is encountered.

Dependencies:
- Core SCSI/SAS headers: `scsi_transport_sas.h`, `libsas.h`, `sas_ata.h`.
- Runtime PM because queue-based PHY work uses it elsewhere.

Integration role:
- Shared contract for all libsas implementation files shown here. It exposes internal work/event/task interfaces while hiding external transport details behind inline adapters.

Risks:
- Several inlines cast SAS addresses through `SAS_ADDR(...)` or direct `u64` equality assumptions; this is efficient but couples behavior to address representation macros defined elsewhere.
- Stubbed ATA behavior means non-ATA builds still discover SATA presence but return operational failures; callers must handle that correctly.

Study notes:
- This header is the quickest map of subsystem boundaries: LLDD hooks, transport hooks, discovery, SMP, ATA, and EH interfaces are all visible here.
- `struct sas_phy_data` is the key to understanding why PHY reset/enable requests are serialized through libsas workqueues.

## `sources/bpf-next/drivers/scsi/libsas/sas_phy.c`
Purpose: SAS PHY registration and PHY-event handling.

Important symbols/configuration:
- PHY event workers:
  - `sas_phye_loss_of_signal()`: clears `phy->error`, deforms port.
  - `sas_phye_oob_done()`: only clears error count.
  - `sas_phye_oob_error()`: deforms port; if no port exists and PHY is enabled, escalates from hard resets on first two failures to disabling PHY on third.
  - `sas_phye_spinup_hold()`: asks LLDD to release spinup hold.
  - `sas_phye_resume_timeout()`: if PHY is still suspended, clears suspend state and deforms port.
  - `sas_phye_shutdown()`: disables a bursty PHY via LLDD and resets `in_shutdown`.
- `sas_register_phys()` / `sas_unregister_phys()`: allocate/add/remove transport `sas_phy` objects for each `asd_sas_phy`, initialize locks/list linkage, and seed transport-visible identify/linkrate fields as unknown.
- `sas_phy_event_fns[PHY_NUM_EVENTS]`: indexed dispatch table from PHY event enum to worker function.

Dependencies:
- Transport APIs `sas_phy_alloc()`, `sas_phy_add()`, `sas_phy_delete()`, `sas_phy_free()`.
- LLDD callback `lldd_control_phy()`.
- Port-side teardown via `sas_deform_port()`.

Integration role:
- Converts low-level PHY state changes into transport-visible object lifecycle and libsas recovery actions. `sas_init.c` and LLDDs queue events; this file defines what each event means.

Risks:
- OOB error escalation is stateful on `phy->error`; repeated transient failures can disable a PHY entirely.
- `sas_phye_shutdown()` assumes LLDD disable support and logs rather than recovering if disable fails.
- Rollback in `sas_register_phys()` is correct for already-added PHYs only; partially initialized current PHY is explicitly freed before rollback.

Study notes:
- The `sas_phy_event_fns` table is central ABI-like glue: event enum ordering must stay aligned with producers elsewhere.
- Compare `PHYE_RESUME_TIMEOUT` handling here with `_sas_resume_ha()` in `sas_init.c`.

## `sources/bpf-next/drivers/scsi/libsas/sas_port.c`
Purpose: SAS port formation/deformation logic, wide-port grouping, and port-event handling.

Important symbols/configuration:
- `phy_is_wideport_member()`: tests whether a PHY belongs to a port by attached SAS address and optionally local SAS address if `sas_ha->strict_wide_ports` is set.
- `sas_resume_port()`: LLDD notification on port re-formation, clears `port->suspended`, revalidates all existing devices, resets expander change counts, and queues `DISCE_RESUME`.
- `sas_form_port_add_phy()`: attaches a PHY to a port, updates masks/counts/identify info, and initializes or widens aggregate link properties.
- `sas_form_port()`: main attach path. Reuses an existing wide port or first free port slot, allocates transport `sas_port` lazily, notifies LLDD, kicks discovery, and forces expander revalidation after initial discovery.
- `sas_deform_port()`: inverse operation. Removes device topology, deletes transport port or PHY membership, updates masks/counts, notifies LLDD, and queues expander revalidation if members remain.
- Port event workers: `sas_porte_bytes_dmaed()`, `sas_porte_broadcast_rcvd()`, `sas_porte_link_reset_err()`, `sas_porte_timer_event()`, `sas_porte_hard_reset()`.
- Registration: `sas_init_port()`, `sas_register_ports()`, `sas_unregister_ports()`.
- `sas_port_event_fns[PORT_NUM_EVENTS]`: indexed event dispatch table.

Dependencies:
- Discovery layer: `sas_discover_event()`, `sas_unregister_domain_devices()`, `sas_destruct_devices()`, `sas_notify_lldd_dev_found()`.
- Transport APIs: `sas_port_alloc()`, `sas_port_add()`, `sas_port_add_phy()`, `sas_port_delete_phy()`, `sas_port_delete()`.
- Internal locking with `phy_port_lock`, per-port `phy_list_lock`, and `dev_list_lock`.

Integration role:
- This file converts raw link/attach information into transport ports and domain-discovery triggers. It is the topology assembly point between PHY events and device discovery.

Risks:
- `sas_form_port()` flushes `disco_q` synchronously; this simplifies ordering but can amplify latency under event storms.
- Several paths depend on address equality via raw `memcmp` or `u64` zero checks on address buffers.
- Port destruction and revalidation mix topology changes with LLDD callbacks, so lock/ordering assumptions are important.

Study notes:
- Wide-port behavior is driven entirely by address matching plus `strict_wide_ports`.
- Port lifecycle here directly feeds device enumeration/revalidation, so it is useful to trace `DISCE_DISCOVER_DOMAIN` and `DISCE_REVALIDATE_DOMAIN` into discovery code not shown.

## `sources/bpf-next/drivers/scsi/libsas/sas_scsi_host.c`
Purpose: SCSI host glue for libsas: queueing commands, translating task completion status, running error handling, issuing internal aborts/TMFs, and binding SAS devices to SCSI targets/devices.

Important symbols/configuration:
- Command execution:
  - `sas_create_task()`: builds SSP `sas_task` from `scsi_cmnd`, sets LUN, scatterlist, data direction, and completion callback.
  - `sas_queuecommand()`: fast-path dispatch; SATA commands go through libata `ata_sas_queuecmd()`, SAS commands through LLDD `lldd_execute_task()`.
  - `sas_end_task()` / `sas_scsi_task_done()`: translate `task_status_struct` into `scsi_cmnd->result`, copy sense, set residuals, free task, and invoke `scsi_done()`.
- EH plumbing:
  - `sas_eh_abort_handler()`, `sas_eh_device_reset_handler()`, `sas_eh_target_reset_handler()`.
  - `sas_scsi_find_task()`: repeated abort/query loop deciding whether a task is done, aborted, still at LU, or needs stronger recovery.
  - `sas_recover_lu()` and `sas_recover_I_T()`: escalating TMF recovery.
  - `sas_eh_handle_sas_errors()` and `sas_scsi_recover_host()`: main host recovery loop; freezes task completion with `SAS_HA_FROZEN`, resolves pending commands, delegates SATA EH, handles queued directed resets, and retries while `eh_active` remains nonzero.
- Directed reset queueing: `sas_queue_reset()` enqueues LU or nexus resets onto `ha->eh_dev_q` and schedules SCSI EH.
- Device binding/config:
  - `sas_find_dev_by_rphy()`, `sas_target_alloc()`, `sas_target_destroy()`.
  - `sas_sdev_init()`, `sas_sdev_configure()`, `sas_change_queue_depth()`, `sas_ioctl()`, `sas_bios_param()`.
- Internal commands:
  - `sas_task_internal_done()`, `sas_task_internal_timedout()`.
  - `sas_execute_internal_abort()` and wrappers for single-device vs all-device abort.
  - `sas_execute_tmf()` plus SSP wrappers `sas_abort_task_set()`, `sas_clear_task_set()`, `sas_lu_reset()`, `sas_query_task()`, `sas_abort_task()`.
  - `sas_task_abort()`: LLDD-to-upper-layer abort notification; special-cases libsas internal tasks and SATA tasks.
- Firmware-based address request: `sas_request_addr()` loads firmware blob `"sas_addr"` and parses hex into a SAS address.

Dependencies:
- LLDD domain callbacks are pervasive: execute, abort, query, various resets, clear nexus, timeout hooks, TMF completion hooks.
- libata for SATA queueing, EH, queue-depth, and ioctl handling.
- SCSI EH/core helpers: `scsi_eh_finish_cmd()`, `scsi_eh_get_sense()`, `scsi_eh_ready_devs()`, `scsi_schedule_eh()`.

Integration role:
- This is the command/control-plane core for SAS I/O. It sits between SCSI midlayer semantics and LLDD transport execution, including the full recovery escalation ladder.

Risks:
- Error handling is deliberately complex and stateful; correctness depends on `host_scribble`, `task_state_flags`, `SAS_HA_FROZEN`, and device/port lifetime staying coherent.
- `sas_scsi_find_task()` retries abort/query up to five times with no backoff.
- TMF/internal-abort code uses timers/completions and can return mixed transport/TMF errno-style results; callers need to distinguish them.
- `sas_request_addr()` accepts a short firmware file as long as `fw->size >= 16`; parsing length is based on `strnlen()` over firmware data, so malformed content handling depends on `hex2bin()`.

Study notes:
- Read this as three layers: normal I/O, SCSI EH escalation, and internal management commands.
- The SATA split is consistent throughout: many public entry points branch early to libata behavior.

## `sources/bpf-next/drivers/scsi/libsas/sas_task.c`
Purpose: small task-status helper for SSP response IU parsing.

Important symbols/configuration:
- `sas_ssp_task_response()`: fills `task->task_status` from `struct ssp_response_iu`.
  - Sets `resp = SAS_TASK_COMPLETE`.
  - Maps `iu->datapres`:
    - `SAS_DATAPRES_NO_DATA`: use `iu->status`.
    - `SAS_DATAPRES_RESPONSE_DATA`: use `iu->resp_data[3]`.
    - `SAS_DATAPRES_SENSE_DATA`: forces `SAS_SAM_STAT_CHECK_CONDITION`, bounds/copies sense buffer, and warns if transport status is not `SAM_STAT_CHECK_CONDITION`.
    - default: conservative `CHECK_CONDITION`.

Dependencies:
- SAS protocol types from `<scsi/sas.h>` / `<scsi/libsas.h>`.
- Buffer-size constants like `SAS_STATUS_BUF_SIZE`.

Integration role:
- This is a leaf helper likely called by LLDD completion paths before `sas_end_task()` in `sas_scsi_host.c` interprets the normalized `task_status`.

Risks:
- `SAS_DATAPRES_RESPONSE_DATA` blindly trusts `resp_data[3]` as status encoding.
- Unknown `datapres` values degrade to `CHECK_CONDITION`, which is safe but may hide protocol-specific nuance.

Study notes:
- This file is intentionally narrow: it standardizes SSP completion decoding so higher layers can stay transport-agnostic.

## `sources/bpf-next/drivers/scsi/lpfc/Makefile`
Purpose: Kbuild definition for the `lpfc` Fibre Channel HBA driver.

Important symbols/configuration:
- `ccflags-$(GCOV) := -fprofile-arcs -ftest-coverage` and `-O0`: enables coverage instrumentation when `GCOV` is set.
- `ifdef WARNINGS_BECOME_ERRORS` adds `-Werror`.
- `obj-$(CONFIG_SCSI_LPFC) := lpfc.o`: builds a single aggregated module/object when the config is enabled.
- `lpfc-objs := ...`: object list merged into `lpfc.o`, including SCSI, NVMe, target, debugfs, and discovery sources.

Dependencies:
- Kernel Kbuild config symbols `CONFIG_SCSI_LPFC`, `GCOV`, and optional `WARNINGS_BECOME_ERRORS`.

Integration role:
- Defines build composition and compile flags only; the object list shows the driver spans memory, SLI transport, CT/ELS, discovery, SCSI, attributes, virtualization, debugfs, and NVMe/NVMe-target support.

Risks:
- `-Werror` can make toolchain-version drift a build blocker.
- GCOV forces `-O0`, which materially changes timing/layout for debugging or perf-sensitive repros.

Study notes:
- The object list is a useful subsystem map for `lpfc`; `lpfc.h` is shared state across most of these compilation units.

## `sources/bpf-next/drivers/scsi/lpfc/lpfc.h`
Purpose: primary internal header for the `lpfc` Fibre Channel HBA driver. It defines driver-wide constants, protocol/state enums, DMA/container types, vport/HBA core structs, feature flags, and many inline helpers.

Important symbols/configuration:
- Revision/device constants: `LPFC_SLI_REV{2,3,4}`, PCI device group flags, queue/depth/link-speed limits.
- DMA/container types: `lpfc_dmabuf`, `lpfc_dma_pool`, `hbq_dmabuf`, `rqb_dmabuf`, mailbox extension context, expedite pool, RAS logging buffers.
- Firmware/feature/VPD structures:
  - `lpfc_vpd_t` with endian-sensitive bitfields for SLI3 feature capabilities.
  - congestion-management structs `lpfc_cgn_param`, `lpfc_cgn_info`, `lpfc_cgn_stat`, `lpfc_cgn_acqe_stat`.
  - VMID-related types `lpfc_vmid`, `lpfc_vmid_context`, priority-range metadata.
- State enums:
  - discovery and HBA lifecycle: `enum discovery_state`, `enum hba_state`.
  - generic flags: `enum lpfc_hba_flag`, `enum lpfc_fc_flag`, `enum lpfc_load_flag`, `enum lpfc_hba_bit_flags`.
  - interrupt/channel/temperature/ras helper enums.
- Core objects:
  - `struct lpfc_vport`: per-port discovery/session state, timers, work flags, VMID settings, FDMI masks, NVMe localport.
  - `struct lpfc_hba`: enormous per-adapter state block with function-pointer jump tables for SCSI/IOCB/MBOX/SLI ops, queues, timers, memory pools, PCI BAR mappings, config tunables, stats, debugfs state, CMF/congestion state, and port lists.
- Inline helpers:
  - `lpfc_shost_from_vport()`, `lpfc_set_loopback_flag()`, `lpfc_is_link_up()`, `lpfc_worker_wake_up()`.
  - MMIO wrappers `lpfc_readl()` and `lpfc_sli_read_hs()`.
  - ring/CPU helpers `lpfc_phba_elsring()`, `lpfc_next_online_cpu()`, `lpfc_next_present_cpu()`.
  - `lpfc_sli4_mod_hba_eq_delay()` writes SLI4 EQ delay register.
  - `DECLARE_ENUM2STR_LOOKUP(...)` macro for enum-to-string tables.
  - VMID feature gate `lpfc_is_vmid_enabled()`.
  - accessor shims `get_job_*()` that abstract SLI3 vs SLI4 field layout for IOCB/WQE completion parsing.

Dependencies:
- SCSI host layer, workqueues, timers, hash tables, PCI/MMIO helpers, NVMe FC target/local-port types, many driver-private structs declared elsewhere.
- Significant ABI coupling to hardware/firmware layouts through packed/leXX fields, bitfields, BAR offsets, and queue register formats.

Integration role:
- This header is the structural backbone of the driver. It centralizes both software architecture and hardware-facing layout/flag contracts used across the whole `lpfc-objs` set.

Risks:
- `struct lpfc_hba` is very large and multiplexes many responsibilities; changes can ripple broadly and silently.
- Multiple unions/bitfields/endian-conditional layouts and SLI3/SLI4 dual-path accessors are easy places for subtle compatibility bugs.
- Inline MMIO helpers encode hardware error assumptions such as `0xffffffff` meaning failure.
- Comments explicitly warn that some structure alignment must match firmware; any field edits are ABI-sensitive.

Study notes:
- Treat this header as the driver’s control-plane schema.
- The function-pointer tables near the top of `struct lpfc_hba` are key to understanding how the same driver supports different SLI generations and modes without pervasive `if` ladders.
- The `get_job_*()` helpers are a compact example of that abstraction strategy.
