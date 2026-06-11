## `sources/bpf-next/drivers/scsi/scsi_logging.h`
- Purpose: defines the SCSI midlayer debug/logging bitfield layout and the macros used throughout drivers/scsi to gate logging code at compile time and runtime.
- Important symbols: `scsi_logging_level` is a 32-bit word split into ten 3-bit fields (`SCSI_LOG_*_SHIFT`, `SCSI_LOG_*_BITS`) for areas like error recovery, timeout, scan, queueing, completion, and ioctl.
- Configuration behavior: under `CONFIG_SCSI_LOGGING`, `SCSI_LOG_LEVEL()` extracts a field and `SCSI_CHECK_LOGGING()` runs `CMD` only if the configured level is greater than the requested threshold; otherwise all helpers collapse to no-ops.
- Integration role: higher-level macros such as `SCSI_LOG_SCAN_BUS()` and `SCSI_LOG_MLQUEUE()` are the stable interface used elsewhere, so callers do not manipulate the global bitfield directly.
- Risks/study notes: the comparison is `configured > LEVEL`, not `>=`, so level semantics are slightly non-obvious; `CMD` is statement-like and may contain side effects, but the do/while wrappers keep macro expansion safe.

## `sources/bpf-next/drivers/scsi/scsi_netlink.c`
- Purpose: minimal kernel-side netlink endpoint for SCSI transport messages on `NETLINK_SCSITRANSPORT`.
- Important symbols: exported global `scsi_nl_sock`; receive handler `scsi_nl_rcv_msg()`; lifecycle hooks `scsi_netlink_init()` and `scsi_netlink_exit()`.
- Validation path: the receiver checks netlink header size, type `SCSI_TRANSPORT_MSG`, SCSI netlink header `version`/`magic`, `CAP_SYS_ADMIN`, and payload length before dispatching.
- Integration role: this is wired into subsystem startup via `scsi_priv.h`; messages are intended to be routed by transport id and message type, but only the generic `SCSI_NL_TRANSPORT` branch exists here and vendor dispatch is still unresolved (`-ESRCH`).
- Risks/study notes: functionality is intentionally skeletal; unknown transports yield `-ENOENT`, and even the known transport path does not locate a real driver. ACKs are sent on error or `NLM_F_ACK`, so userspace gets protocol feedback even though message handling is mostly unimplemented.

## `sources/bpf-next/drivers/scsi/scsi_pm.c`
- Purpose: provides SCSI bus power-management glue for both system sleep and runtime PM.
- Important symbols: `scsi_bus_pm_ops`; sleep helpers `scsi_bus_suspend_common()` / `scsi_bus_resume_common()`; runtime hooks `scsi_runtime_suspend()`, `scsi_runtime_resume()`, `scsi_runtime_idle()`; exported autopm helpers for device/host and non-exported target helpers.
- Dependencies: uses PM core callbacks from the bound driver (`dev->driver->pm`), block-layer runtime PM helpers like `blk_pre_runtime_suspend()`, and SCSI helpers such as `scsi_device_quiesce()`, `scsi_device_resume()`, and `scsi_complete_async_scans()`.
- Integration role: `scsi_sysfs.c` installs `scsi_bus_pm_ops` onto `scsi_bus_type`, so every SCSI device on that bus inherits these suspend/resume behaviors.
- Risks/study notes: host/target runtime hooks are marked as future extension points only; `scsi_autopm_get_*()` normalizes `-EACCES` to success, so callers must understand that “PM unavailable” is treated as non-fatal rather than propagated.

## `sources/bpf-next/drivers/scsi/scsi_priv.h`
- Purpose: private internal header for the SCSI midlayer, centralizing internal enums, helpers, and cross-file declarations.
- Important symbols: internal status enum `scsi_ml_status`, helper `scsi_ml_byte()`, `SCSI_SENSE_VALID()`, `SCSI_CMD_RETRIES_NO_LIMIT`, and a wide set of subsystem prototypes for hosts, scanning, error handling, sysfs, procfs, sysctl, netlink, PM, and device handlers.
- Configuration behavior: many declarations are wrapped in `CONFIG_*` gates and replaced with inline stubs or constants, allowing callers to compile without repeated `#ifdef`s.
- Integration role: this is the shared contract among the `.c` files in this subset; it exposes the subsystem seams, especially scan/proc/sysfs/PM entry points.
- Risks/study notes: because this is private API, symbol semantics are tightly coupled to midlayer internals. The stubs hide feature absence cleanly, but they also make it easy to miss when functionality is compiled out.

## `sources/bpf-next/drivers/scsi/scsi_proc.c`
- Purpose: implements legacy `/proc/scsi` support for host-specific debug/info files and the classic `/proc/scsi/scsi` add/remove interface.
- Important symbols: `scsi_proc_entry` tracks a proc directory per `scsi_host_template`; `scsi_proc_hostdir_add/rm()` manage per-template directories; `scsi_proc_host_add/rm()` manage per-host files; `proc_scsi_write()` parses `"scsi add-single-device"` and `"scsi remove-single-device"`.
- Dependencies: procfs (`proc_mkdir`, `proc_create_data`, `remove_proc_entry`), seq_file iteration, SCSI lookup/remove/scan helpers, and `scsi_bus_type` iteration for listing attached devices.
- Integration role: low-level drivers expose `show_info` / `write_info` through their host template; userspace can also trigger manual scans/removals through procfs instead of sysfs.
- Risks/study notes: the user command parser is deliberately simple and legacy; it assumes fixed string prefixes and decimal parsing via `simple_strtoul()`. The exposed add/remove mechanism is noted in comments as mostly relevant to older parallel-SCSI style addressing.

## `sources/bpf-next/drivers/scsi/scsi_proto_test.c`
- Purpose: KUnit coverage for binary layout and bitfield interpretation of structures from `<scsi/scsi_proto.h>`.
- Important symbols: single test case `test_scsi_proto()` checks `struct scsi_io_group_descriptor`, `struct scsi_stream_status`, and `struct scsi_stream_status_header` using byte arrays overlaid onto the structs.
- Dependencies: KUnit, `get_unaligned_be16/32()`, and the public SCSI protocol header.
- Integration role: ABI-facing sanity test for packed/protocol structure definitions rather than runtime driver behavior.
- Risks/study notes: this test is sensitive to compiler-visible struct layout and endianness expectations encoded in the header. It is narrow but valuable because protocol bitfield regressions can silently break wire-format parsing.

## `sources/bpf-next/drivers/scsi/scsi_sas_internal.h`
- Purpose: internal SAS transport declaration that packages transport template state, function tables, and per-object sysfs attribute storage.
- Important symbols: `struct sas_internal` contains `scsi_transport_template`, pointers to SAS function templates, fixed-size arrays of `device_attribute`, transport containers, and null-terminated attribute pointer arrays for hosts, PHYs, ports, rphys, end devices, and expanders.
- Configuration/detail: attribute counts are compile-time constants (`SAS_HOST_ATTRS`, `SAS_PHY_ATTRS`, etc.), which size both the backing storage and the exported pointer arrays.
- Integration role: bridges SAS transport-specific metadata into generic SCSI transport/sysfs infrastructure; `to_sas_internal()` recovers the enclosing object from a transport template pointer.
- Risks/study notes: array sizes are hard-coded and must stay synchronized with the actual attribute population logic elsewhere; a mismatch would be structural rather than type-checked.

## `sources/bpf-next/drivers/scsi/scsi_scan.c`
- Purpose: core SCSI discovery pipeline for targets and LUNs, including synchronous/asynchronous host scans, REPORT LUNS scanning, sequential fallback scanning, device allocation, and limited rescan/resume helpers.
- Important symbols/configuration: module params `max_luns`, `scan` (`sync`, `async`, `manual`, `none`), and `inq_timeout`; async infrastructure `scanning_hosts` and `async_scan_data`; main flows `scsi_scan_host()`, `scsi_scan_target()`, `scsi_scan_host_selected()`, `__scsi_add_device()`.
- Dependencies: block MQ queue allocation and queue limits, runtime PM helpers from `scsi_pm.c`, sysfs creation/removal from `scsi_sysfs.c`, blacklist/device-quirk lookup, transport callbacks (`target_alloc`, `sdev_init`, `sdev_configure`, `user_scan`), and command execution helpers for `INQUIRY` and `REPORT LUNS`.
- Integration role: this file is the subsystem’s discovery engine. It allocates `scsi_target` / `scsi_device`, probes with `INQUIRY`, applies blacklist flags, configures queues, optionally adds devices to sysfs immediately or defers publication until async scanning completes.
- Risks: a lot of behavior depends on device quirks (`BLIST_*`), transport callbacks, and current `scan` mode. The code carefully handles dying targets, short inquiry data, pseudo devices, and async ordering, but these are all subtle lifetime/visibility edges.
- Study notes: follow the call chain `scsi_scan_host()` -> `do_scsi_scan_host()` -> `scsi_scan_host_selected()` / `__scsi_scan_target()` -> `scsi_probe_and_add_lun()` -> `scsi_probe_lun()` + `scsi_add_lun()`. That path captures most subsystem policy.

## `sources/bpf-next/drivers/scsi/scsi_sysctl.c`
- Purpose: registers a small sysctl interface under `dev/scsi`.
- Important symbols: only one table entry, `logging_level`, backed by `scsi_logging_level` and handled by `proc_dointvec_minmax` with bounds `SYSCTL_ZERO` to `SYSCTL_INT_MAX`.
- Dependencies: sysctl core plus `scsi_logging.h`.
- Integration role: runtime control plane for the logging macros defined in `scsi_logging.h`; this is how userspace can adjust subsystem debug verbosity without rebuilding.
- Risks/study notes: scope is intentionally narrow. Because the logging word multiplexes many 3-bit fields, userspace needs external knowledge of the bit layout to set meaningful values.

## `sources/bpf-next/drivers/scsi/scsi_sysfs.c`
- Purpose: implements the SCSI bus, class, device lifecycle, and host/device sysfs attributes.
- Important symbols: `scsi_bus_type`, `sdev_class`, `scsi_sysfs_register/unregister()`, `scsi_sysfs_add_sdev()`, `__scsi_remove_device()`, `scsi_remove_target()`, `__scsi_register_driver()`, `scsi_sysfs_device_initialize()`, and the large attribute tables for hosts and devices.
- Dependencies: core driver model (`bus_register`, `device_add`, `class_register`), runtime PM, block layer, transport helpers, device handler hooks, BSG registration, VPD storage, and scan/PM helpers from sibling files.
- Integration role: this is the publication and teardown layer. `scsi_scan.c` discovers/configures objects; this file makes them visible to the driver core and userspace, exposes control knobs like `scan`, `state`, `delete`, `timeout`, `queue_depth`, VPD/inquiry binary attrs, and handles device/target removal semantics.
- Risks: teardown is complex and non-reentrant, with explicit state transitions (`SDEV_CANCEL`, `SDEV_DEL`), queue destruction, work cancellation, and target reaping. Attribute visibility is dynamic and depends on callbacks and cached VPD pages, so ordering bugs here would be expensive.
- Study notes: the key lifetime boundary is `scsi_sysfs_device_initialize()` versus `scsi_sysfs_add_sdev()`: the former creates and links objects internally, the latter publishes them.

## `sources/bpf-next/drivers/scsi/scsi_trace.c`
- Purpose: decodes selected SCSI CDBs into trace-friendly strings for tracepoints.
- Important symbols: parser entry `scsi_trace_parse_cdb()` and opcode/service-action-specific helpers for READ/WRITE 6/10/12/16/32, `UNMAP`, `SERVICE_ACTION_IN_16`, maintenance in/out, ZBC in/out, and `WRITE_ATOMIC_16`.
- Dependencies: `trace_seq`, unaligned big-endian access helpers, and opcode definitions from `<trace/events/scsi.h>` / SCSI headers included there.
- Integration role: used by tracing infrastructure to turn raw CDB bytes into readable fields such as `lba`, `txlen`, `alloc_len`, `protect`, `unmap`, or zone/action information.
- Risks/study notes: unknown opcodes or unsupported service actions degrade to `"UNKNOWN"` or `"-"`, so coverage is selective, not exhaustive. The functions assume the caller supplied a CDB buffer long enough for the decoded fields.

## `sources/bpf-next/drivers/scsi/scsi_transport_api.h`
- Purpose: tiny internal header declaring the transport-facing error-handler trigger.
- Important symbols: `scsi_schedule_eh(struct Scsi_Host *shost)`.
- Dependencies: relies on `struct Scsi_Host` being visible from including context; no includes are present here.
- Integration role: provides a minimal API surface for transport code to request SCSI error handling without pulling in broader private headers.
- Risks/study notes: the header is intentionally thin; semantics and implementation are entirely elsewhere, so this file is mainly a dependency-management boundary.
