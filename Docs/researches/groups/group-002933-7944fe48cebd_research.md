## `sources/bpf-next/drivers/nvme/host/fc.c`

Purpose: host-side NVMe/FC transport implementation. It bridges NVMe core and a Fibre Channel LLDD via `struct nvme_fc_port_template` callbacks, owns FC local/remote port objects, creates FC-NVMe associations/connections, and drives request/timeout/error-recovery paths.

Important symbols/configuration:
- Core objects: `nvme_fc_lport`, `nvme_fc_rport`, `nvme_fc_ctrl`, `nvme_fc_queue`, `nvme_fc_fcp_op`, `nvmefc_ls_req_op`, `nvmefc_ls_rcv_op`.
- State/flags: queue bits `NVME_FC_Q_CONNECTED` / `NVME_FC_Q_LIVE`, controller bits `ASSOC_ACTIVE` / `ASSOC_FAILED` / `FCCTRL_TERMIO`, FCP op states `FCPOP_STATE_*`.
- Defaults: `NVME_FC_DEFAULT_DEV_LOSS_TMO`, `NVME_FC_DEFAULT_RECONNECT_TMO`, `FCNVME_TRADDR_LENGTH`.
- Transport registration: `nvme_fc_transport` with `.create_ctrl = nvme_fc_create_ctrl`; module init also registers a synthetic `fc` class/device for uevents and sysfs attributes.

Dependencies:
- NVMe host core and fabrics helpers from `nvme.h` / `fabrics.h`.
- FC/NVMe UAPI structs from `linux/nvme-fc*.h`, `uapi/scsi/fc/*`.
- LLDD-supplied callbacks such as `ls_req`, `ls_abort`, `fcp_io`, `fcp_abort`, `create_queue`, `delete_queue`, `xmt_ls_rsp`, `map_queues`.
- blk-mq tagsets and request lifecycle hooks.

Integration role:
- Port management: `nvme_fc_register_localport` / `nvme_fc_register_remoteport` create resumable FC objects with kref + ida numbering; unregister paths mark objects `FC_OBJSTATE_DELETED` and trigger device-loss or deletion callbacks.
- Link service handling: synchronous/asynchronous LS send paths build FC-NVMe create/disconnect requests, validate ACC/RJT payloads, and receive/dispatch inbound LS requests through `lsrcv_work`.
- I/O path: blk-mq ops initialize per-request FC IU state, map data/response DMA, submit via LLDD `fcp_io`, translate completions in `nvme_fc_fcpio_done`, and escalate transport-level failures to controller reset.
- Recovery: transport errors, remote-port loss, disconnect LS, and timeouts converge on association teardown/reconnect logic through `nvme_fc_error_recovery`, `nvme_fc_delete_association`, and delayed `connect_work`.

Risks:
- Very high concurrency complexity: global and per-rport/per-ctrl locks, workqueues, krefs, list membership, and queue teardown all interact.
- I/O abort completion accounting depends on `FCCTRL_TERMIO`, `iocnt`, and `ioabort_wait`; mistakes here would deadlock resets or leak aborted requests.
- LS receive/send paths rely on precise payload validation and deferred response transmission during disconnect handling.
- `NULL` DMA device support is intentionally special-cased for loopback-style drivers; real hardware paths must tolerate both branches correctly.

Study notes:
- Best reading order is port registration -> controller allocation/init -> association creation -> blk-mq request path -> teardown/reconnect.
- `nvme_fc_create_association` and `nvme_fc_delete_association` are the transport lifecycle centerpieces.
- The file exposes LLDD-facing symbols (`EXPORT_SYMBOL_GPL`) and also acts as the NVMe-fabrics transport plugin.

## `sources/bpf-next/drivers/nvme/host/fc.h`

Purpose: shared FC-NVMe link-service helpers and validation constants used by host and target transport code.

Important symbols/configuration:
- `union nvmefc_ls_requests` and `union nvmefc_ls_responses` provide aligned storage for all supported FC-NVMe LS payload variants.
- `validation_errors[]` and `nvmefc_ls_names[]` are the local decode tables for request/response validation and logging.
- Helpers:
  - `nvme_fc_format_rsp_hdr` builds the common ACC/RJT header.
  - `nvme_fc_format_rjt` formats an LS reject payload.
  - `nvmefc_fmt_lsreq_discon_assoc` formats Disconnect Association requests.
  - `nvmefc_vldt_lsreq_discon_assoc` validates Disconnect Association request layout and legacy scope encoding.

Dependencies:
- FC-NVMe descriptor/layout types from the public FC/NVMe headers included by users of this header.
- Endianness helpers such as `cpu_to_be32`, `cpu_to_be64`, and `fcnvme_lsdesc_len`.

Integration role:
- `fc.c` uses these helpers to build outbound disconnect requests, reject unsupported inbound LS requests, and stringify validation failures.
- The header is the small shared protocol utility layer between host transport implementation and any peer code using the same FC-NVMe LS structures.

Risks:
- `validation_errors` and `nvmefc_ls_names` are plain `static char *` arrays in a header, so each includer gets a separate writable definition; acceptable internally, but not ideal API hygiene.
- `nvme_fc_format_rjt` passes `FCNVME_LSDESC_RQST` as the response LS command to `nvme_fc_format_rsp_hdr`; that is notable because the helper name suggests an LS RJT response, so this is worth checking against FC-NVMe encoding expectations.
- Validation only covers visible fields; semantic checks beyond descriptor tags/lengths are left to callers.

Study notes:
- This file is protocol glue, not transport policy.
- The `VERR_*` enum values are used as indexes, so ordering is part of the implicit ABI inside this subsystem.

## `sources/bpf-next/drivers/nvme/host/hwmon.c`

Purpose: exposes NVMe controller temperature telemetry and thresholds through the Linux hwmon subsystem.

Important symbols/configuration:
- `struct nvme_hwmon_data` stores `ctrl`, cached SMART log buffer, and a `read_lock`.
- Threshold helpers: `nvme_get_temp_thresh` and `nvme_set_temp_thresh` wrap NVMe feature get/set for `NVME_FEAT_TEMP_THRESH`.
- Read/write/visibility hooks: `nvme_hwmon_read`, `nvme_hwmon_write`, `nvme_hwmon_is_visible`, `nvme_hwmon_read_string`.
- Sensor layout is fixed to composite + eight optional temperature sensors via `nvme_hwmon_info`.

Dependencies:
- NVMe admin helpers from `nvme.h`: `nvme_get_features`, `nvme_set_features`, `nvme_get_log`.
- hwmon core APIs and unit conversion helpers (`kelvin_to_millicelsius`, `millicelsius_to_kelvin`).
- Controller quirks: `NVME_QUIRK_NO_TEMP_THRESH_CHANGE`, `NVME_QUIRK_NO_SECONDARY_TEMP_THRESH`.

Integration role:
- `nvme_hwmon_init` allocates state, prefetches a SMART log, and registers a hwmon device bound to `ctrl->device`.
- `nvme_hwmon_exit` unregisters the hwmon device and frees cached buffers.
- Visibility gates expose only supported attributes based on controller thresholds and populated SMART sensor fields.

Risks:
- `is_visible` relies on `data->log->temp_sensor[]`, which is only refreshed at init and later reads; hot-changing sensor availability would not immediately change sysfs visibility.
- SMART log reads are serialized, but only around runtime reads; threshold reads/writes are separate admin commands and not coalesced.
- On SMART log fetch failure during init, hwmon support is skipped entirely.

Study notes:
- Composite temperature is channel 0; extra sensors are `temp_sensor[channel - 1]`.
- Alarm support is only exposed for the composite temperature (`critical_warning` temperature bit).

## `sources/bpf-next/drivers/nvme/host/ioctl.c`

Purpose: implements NVMe block-device, char-device, namespace-head, and `io_uring` passthrough interfaces for admin and I/O commands.

Important symbols/configuration:
- Access-control flags: `NVME_IOCTL_VEC`, `NVME_IOCTL_PARTITION`.
- `nvme_cmd_allowed` is the policy gate for unprivileged passthrough. It rejects partitions, vendor/fabrics commands, unsupported commands, intrusive command effects, and write-like operations on read-only descriptors unless `CAP_SYS_ADMIN`.
- User-request path: `nvme_alloc_user_request`, `nvme_map_user_request`, `nvme_submit_user_cmd`, `nvme_submit_io`.
- `io_uring` path: `nvme_uring_cmd_io`, `nvme_uring_cmd_end_io`, `nvme_uring_task_cb`, plus command-op dispatchers for namespace and controller devices.
- Compat support: `nvme_to_user_ptr`, `NVME_IOCTL_SUBMIT_IO32`.

Dependencies:
- NVMe core helpers from `nvme.h`, including effects-log checks and request execution.
- Block layer user-mapping APIs and integrity metadata mapping.
- `io_uring` command APIs for async passthrough.

Integration role:
- Serves classic ioctls for block and char devices: namespace-scoped I/O, controller admin commands, reset/rescan, and multiplexed multipath namespace-head ioctls.
- Reuses the same NVMe request allocation path as kernel I/O, but marks requests with `NVME_REQ_USERCMD`.
- Uses command effects (`nvme_passthru_start` / `nvme_passthru_end`) to bracket passthrough commands that may require namespace/controller side effects tracking.

Risks:
- Security correctness is concentrated in `nvme_cmd_allowed`; any mistake there expands unprivileged passthrough surface.
- Metadata and extended-LBA handling in `nvme_submit_io` is subtle; namespace format fields (`ms`, `pi_size`, `NVME_NS_EXT_LBAS`) change how user buffers are interpreted.
- `nvme_map_user_request` has a dead local `bio` variable in the error path; cleanup actually relies on `req->bio`, so this is worth checking if refactored.
- `io_uring` completion chooses inline completion only for matching poll context; cross-ring cases intentionally defer through task_work.

Study notes:
- Namespace-head ioctls drop the SRCU read lock early for controller-wide commands to avoid deletion deadlocks.
- `NVME_IOCTL_IO_CMD` on the controller char device is explicitly deprecated and only allowed when exactly one namespace exists.

## `sources/bpf-next/drivers/nvme/host/multipath.c`

Purpose: native NVMe multipath and ANA management for namespace-head devices, including path selection, requeue/failover behavior, sysfs policy knobs, and delayed removal.

Important symbols/configuration:
- Global policy/module params: `multipath`, `multipath_always_on`, `iopolicy` with values `NVME_IOPOLICY_NUMA`, `NVME_IOPOLICY_RR`, `NVME_IOPOLICY_QD`.
- Request helpers: `nvme_failover_req`, `nvme_mpath_start_request`, `nvme_mpath_end_request`.
- Path selection: `nvme_find_path` dispatches to `nvme_numa_path`, `nvme_round_robin_path`, or `nvme_queue_depth_path`.
- ANA handling: `nvme_read_ana_log`, `nvme_parse_ana_log`, `nvme_update_ana_state`, `nvme_anatt_timeout`.
- Namespace-head lifecycle: `nvme_mpath_alloc_disk`, `nvme_mpath_set_live`, `nvme_mpath_remove_disk`, `nvme_remove_head_work`, requeue and partition-scan work items.
- Sysfs attributes: subsystem `iopolicy`; per-path `ana_grpid`, `ana_state`, `queue_depth`, `numa_nodes`; per-head `delayed_removal_secs`.

Dependencies:
- `nvme.h` core data structures, especially `nvme_ns_head`, `nvme_ns`, `nvme_ctrl`, and multipath-related flags.
- Block layer bio requeue/freeze APIs.
- SRCU and subsystem locking for concurrent path lookup and namespace list mutation.

Integration role:
- Creates the shared multipath disk and cdev for eligible namespaces.
- Redirects bios submitted to the namespace-head device onto a selected live path, or requeues/fails them if no usable path exists.
- Maintains ANA state and current-path caches per NUMA node, and exposes policy/runtime state to sysfs.

Risks:
- Heavy SRCU + workqueue + delayed-removal concurrency; current-path caches, `head->list`, and disk lifetime must remain synchronized.
- ANA parsing trusts controller-reported group counts and sizes but does guard with bounds checks and warnings; malformed logs can still force controller reset or ANA disablement.
- Requeue behavior depends on `delayed_removal_secs` / `NVME_NSHEAD_QUEUE_IF_NO_PATH`; misconfiguration can trade fast failure for indefinite-looking retries during outages.
- Round-robin intentionally skips the current path once; understanding fallback behavior matters when debugging path stickiness.

Study notes:
- `nvme_available_path` distinguishes “usable now” from “might recover soon”; that distinction drives fail vs requeue.
- `nvme_mpath_add_sysfs_link` is careful to avoid duplicate links by using `NVME_NS_SYSFS_ATTR_LINK`.

## `sources/bpf-next/drivers/nvme/host/nvme.h`

Purpose: central internal host-NVMe header defining core objects, quirks, controller state, request-private data, subsystem/namespace structures, transport ops, and many cross-file inline helpers/prototypes.

Important symbols/configuration:
- Timing/config constants: `NVME_IO_TIMEOUT`, `NVME_ADMIN_TIMEOUT`, `NVME_DEFAULT_KATO`, `NVME_CTRL_PAGE_SIZE`, inline SG counts.
- Quirk registry: `enum nvme_quirks` plus `nvme_quirk_name`.
- Core state objects: `struct nvme_request`, `struct nvme_ctrl`, `struct nvme_subsystem`, `struct nvme_ns_head`, `struct nvme_ns`.
- Controller states: `enum nvme_ctrl_state`; flags in `enum nvme_ctrl_flags`.
- Transport interface: `struct nvme_ctrl_ops` with fabrics/metadata/blocking flags and transport callbacks.
- Multipath-facing enums/flags: `enum nvme_iopolicy`, `REQ_NVME_MPATH`, namespace-head flags, ANA-related fields under `CONFIG_NVME_MULTIPATH`.

Dependencies:
- Pulls in the kernel NVMe UAPI/core header set and block-layer infrastructure.
- Uses config conditionals to expose real helpers or stubs for multipath, hwmon, fault injection, zoned block, and host auth.

Integration role:
- Acts as the shared internal contract for all host transport implementations and host-core support files in this directory.
- Encodes common request lifecycle semantics: command-id generation (`nvme_cid`), completion (`nvme_try_complete_req`), ready-state checks (`nvme_check_ready`), namespace/path helpers, and feature capability checks.
- Declares all major subsystem entry points consumed across files: ctrl init/reset/delete, queue management, ioctl, ANA, hwmon, auth, zoning, and passthrough helpers.

Risks:
- This header carries substantial behavior in inline helpers; subtle changes propagate widely.
- Many fields are config-gated, so structure layout and helper availability differ materially across kernel configs.
- `nvme_try_complete_req` combines generation-counter updates, status/result writes, fault injection, and remote completion routing; it is a sensitive ABI point for all transports.
- `nvme_check_ready` special-cases fabrics controllers in `NVME_CTRL_DELETING`, which is easy to miss when reasoning about teardown behavior.

Study notes:
- Read this file as the vocabulary for the rest of `drivers/nvme/host`.
- The multipath and hwmon `#ifdef` sections show exactly which features degrade to no-op stubs when those configs are disabled.
