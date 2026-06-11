## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_ioc.h`
- Purpose: MPI3 control-plane wire definitions for IOC bring-up, facts discovery, queue lifecycle, eventing, persistent event log (PEL), component image download/upload, and generic IO unit control.
- Important symbols/config: `struct mpi3_ioc_init_request`, `mpi3_ioc_facts_request/data`, request/reply queue create/delete structs, `mpi3_event_notification_request/reply`, `mpi3_pel_*` request/reply variants, `mpi3_ci_download/upload_*`, `mpi3_iounit_control_*`. The macros encode message flags, capability bits, event IDs, IOC exception/status meaning, PEL actions/status, CI activation state, and IO unit control opcodes plus parameter slot indexes.
- Dependencies: relies on `union mpi3_version_union`, `union mpi3_sge_union`, and `struct mpi3_comp_image_version` from other MPI headers. All fields use little-endian kernel types (`__le16/__le32/__le64`), so callers must translate explicitly.
- Integration role: this is the message ABI consumed by the `mpi3mr` driver when initializing the controller, reading capabilities, posting event subscriptions, reacting to diag-buffer events, running PEL operations, and performing firmware image management.
- Risks: layout is firmware-ABI-sensitive and uses many reserved/padding fields and flexible-array event payloads; consumers must validate counts like `num_entries`, `event_data_length`, and action-specific parameter indexes carefully. The IO unit control API is intentionally generic, so misuse of `param8/16/32/64` slot macros is easy.
- Study notes: start with `mpi3_ioc_init_request` and `mpi3_ioc_facts_data` to understand bring-up, then `mpi3_event_notification_reply` plus the event data structs to map async firmware events, then `mpi3_pel_*` and `mpi3_ci_*` for management/application paths.

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_pci.h`
- Purpose: small NVMe/PCIe adjunct header defining flags used with MPI3 NVMe encapsulated commands.
- Important symbols/config: `MPI3_NVME_FLAGS_FORCE_ADMIN_ERR_REPLY_*`, `MPI3_NVME_FLAGS_SUBMISSIONQ_*`, and the guard macro `MPI3_NVME_ENCAP_CMD_MAX`.
- Dependencies: no structs here; it supplements request layouts defined elsewhere.
- Integration role: consumed by NVMe pass-through/request-building logic to decide whether an encapsulated command targets admin vs I/O submission queues and how admin error replies are forced.
- Risks: this file is partial by design; it only carries flag bits, so users must pair it with the actual NVMe encapsulated request definition from another header.
- Study notes: read it alongside the NVMe pass-through code in `mpi3mr_app.c`, where queue-format and data-format handling are implemented.

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_sas.h`
- Purpose: SAS-specific MPI3 definitions for device-info bitfields and SMP passthrough messages.
- Important symbols/config: `MPI3_SAS_DEVICE_INFO_*` capability/type bits, `struct mpi3_smp_passthrough_request`, and `struct mpi3_smp_passthrough_reply`.
- Dependencies: request SGEs use `struct mpi3_sge_common` from `mpi30_transport.h`; fields are little-endian wire values.
- Integration role: supports SAS discovery/transport interpretation and direct SMP passthrough from the driver or BSG path.
- Risks: SMP passthrough only exposes one request SGE and one response SGE in-struct, so large or fragmented payload handling must be normalized by the caller before posting.
- Study notes: the `DEVICE_INFO_*` masks are the key bridge from firmware-reported device pages to higher-level “end device vs expander / initiator vs target” logic.

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_tool.h`
- Purpose: MPI3 toolbox/diagnostic buffer wire definitions.
- Important symbols/config: diag buffer types `TRACE` and `FW`, actions `RELEASE/PAUSE/RESUME/CLEAR`, `MPI3_DIAG_BUFFER_POST_MSGFLAGS_SEGMENTED`, and the request structs `mpi3_diag_buffer_post_request` / `mpi3_diag_buffer_manage_request`.
- Dependencies: standalone MPI request layouts, but they rely on common function codes from `mpi30_transport.h`.
- Integration role: directly consumed by host diagnostic buffer allocation/post/release code in `mpi3mr_app.c`.
- Risks: the manage request operates only on type/action, so the driver must keep local buffer-state bookkeeping consistent with firmware state transitions.
- Study notes: this header is small but important because it is the wire contract behind the driver’s trace/FW host diagnostic buffer subsystem.

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_transport.h`
- Purpose: foundational MPI3 transport/system-interface ABI: controller MMIO register map, request/reply headers, reply descriptors, scatter-gather elements, function codes, and IOC status/loginfo values.
- Important symbols/config: `struct mpi3_sysif_registers` models the full register BAR layout; offset/mask macros define register semantics. `union mpi3_reply_descriptors_union` and `struct mpi3_*_reply_descriptor` describe completion queue entries. `union mpi3_sge_union` plus `MPI3_SGE_FLAGS_*`/EEDP macros define data movement. `MPI3_FUNCTION_*` and `MPI3_IOCSTATUS_*` are the driver’s core opcode/status vocabulary.
- Dependencies: other MPI request headers build on these common types; this file in turn depends only on kernel integer/endian types.
- Integration role: every queue post/completion path in `mpi3mr` depends on this file. It also defines the system register layout that queue setup, coalescing control, resets, diag RW, and fault handling use.
- Risks: the register struct and reply/SGE structs are ABI-critical and assume compiler layout matches hardware expectations; any drift in alignment or field interpretation is catastrophic. Reply descriptor type/phase handling is subtle and directly affects queue draining correctness.
- Study notes: start here when tracing low-level controller interaction. The most useful anchors are `mpi3_sysif_registers`, reply descriptor type macros, and the SGE flag encodings used later by BSG/NVMe paths.

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr.h`
- Purpose: umbrella driver header defining compile-time limits, reserved host tags, core runtime structures, transport/device state, and the main driver-internal API.
- Important symbols/config: version strings, queue sizing constants, timeout/reset constants, throttling defaults, diag-buffer sizing defaults, and helper macros like `MPI3MR_SGEFLAGS_SYSTEM_SIMPLE_END_OF_LIST`. Key structs are `mpi3mr_ioc` (central adapter state), `mpi3mr_drv_cmd` (serialized internal command tracker), queue info structs, SAS topology structs, target-device structs, and `diag_buffer_desc`.
- Dependencies: pulls in Linux block/SCSI/PCI APIs, the UAPI BSG header, SAS transport header, and all relevant MPI protocol headers. Many embedded members are direct host-side mirrors of MPI wire/config data.
- Integration role: all `.c` files share this contract. `mpi3mr_ioc` ties together MMIO registers, queue memory, interrupt bookkeeping, reset state, BSG state, target topology, PEL state, and diag-buffer trigger state.
- Risks: `mpi3mr_ioc` is large and highly concurrent, with many booleans/locks/atomics that must stay coherent across IRQ, workqueue, and admin-command paths. Visible maintenance hazards include duplicated declarations (`mpi3mr_check_rh_fault_ioc` appears twice) and duplicated macro definitions (`MPI3MR_MAX_NUM_HDB` appears twice with the same value), which suggest drift risk.
- Study notes: learn the driver from `mpi3mr_ioc`, then `mpi3mr_drv_cmd`, then `mpi3mr_tgt_dev`/SAS structs. The reserved host-tag layout is important because many admin paths key completion handling off fixed tags.

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr_app.c`
- Purpose: user/application-facing control surface for the driver: BSG command handling, host diagnostic buffer lifecycle, trigger refresh/matching, log-data caching, PEL control, MPI/NVMe pass-through, and sysfs attributes.
- Important symbols/config: diag-buffer flow is `mpi3mr_alloc_diag_bufs` -> `mpi3mr_post_diag_bufs` -> `mpi3mr_issue_diag_buf_release` / `mpi3mr_hdbstatuschg_evt_th`. Trigger flow is `mpi3mr_refresh_trigger`, `mpi3mr_global_trigger`, `mpi3mr_event_trigger`, `mpi3mr_reply_trigger`, `mpi3mr_scsisense_trigger`, all funneled through `mpi3mr_process_trigger`. BSG dispatch splits into driver opcodes (`mpi3mr_bsg_process_drv_cmds`) and MPI pass-through (`mpi3mr_bsg_process_mpt_cmds`), with helper builders for generic SGLs, NVMe SGLs, and NVMe PRPs.
- Dependencies: uses `mpi3mr.h`, `linux/bsg-lib.h`, the UAPI `scsi_bsg_mpi3mr.h`, and many MPI request/reply structs/constants from the protocol headers. It depends heavily on `mrioc->init_cmds`, `bsg_cmds`, `pel_*`, `driver_pg2`, `diag_buffers`, and the global adapter list.
- Integration role: this is the main bridge from userspace to firmware-admin operations. It also exposes runtime state to sysfs (`version_fw`, queue counts, logging level, adapter state, firmware fault count, SAS device attributes) and caches asynchronous log/diag artifacts for later retrieval.
- Risks: several request builders assign CPU-native scalars into little-endian wire fields using `leXX_to_cpu` rather than `cpu_to_leXX` in the diag-buffer post path, which is harmless on little-endian but a visible big-endian portability hazard. `mpi3mr_global_trigger()` dereferences `mrioc->driver_pg2` before checking for NULL, unlike `mpi3mr_process_trigger()`. The BSG driver-command helpers often write results into `request_payload` SGs rather than `reply_payload`, which is ABI-coupled and easy to misuse. `mpi3mr_build_nvme_prp()` supports only a single allocated PRP list page and explicitly fails once that is insufficient.
- Study notes: for management-plane behavior, read the BSG dispatchers first. For buffer/DMA mechanics, focus on `mpi3mr_bsg_process_mpt_cmds`, `mpi3mr_bsg_build_sgl`, `mpi3mr_build_nvme_sgl`, and `mpi3mr_build_nvme_prp`. For postmortem capture, the trigger + diag-buffer code is the key subsystem.

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr_debug.h`
- Purpose: driver-local logging and dump helpers.
- Important symbols/config: debug bitmasks `MPI3_DEBUG_*` and the `ioc_*` / `dprint_*` macros that gate logging off `ioc->logging_level`. `dprint_dump()` and `dprint_dump_req()` emit raw dword dumps of request/reply buffers.
- Dependencies: expects an `ioc` object with a `name` field and `logging_level`; also uses kernel logging and `le32_to_cpu`.
- Integration role: included via `mpi3mr.h` and used heavily throughout the driver for categorized logging (`INIT`, `RESET`, `BSG`, `CFG`, `TRANSPORT`, etc.). The sysfs `logging_level` attribute in `mpi3mr_app.c` directly controls these masks.
- Risks: “error” macros such as `dprint_bsg_err`, `dprint_cfg_err`, and `dprint_transport_err` still log via `pr_info`, so severity is semantic rather than kernel-log-level-based. More importantly, the include guard ends before `dprint_dump()` and `dprint_dump_req()`, so repeated inclusion in one translation unit would redefine those inline functions.
- Study notes: use this header as the map for interpreting log-level bitmasks and for understanding which code paths are expected to emit traceable diagnostics during bring-up, pass-through, and reset handling.
