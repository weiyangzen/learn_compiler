## `sources/bpf-next/drivers/soc/qcom/qcom_aoss.c`
- Purpose: Qualcomm AOSS QMP platform driver. It opens a mailbox-backed shared-memory protocol to the Always-On Subsystem, exposes `qmp_send()`/`qmp_get()` APIs, registers a QDSS clock proxy, thermal cooling devices, and debugfs knobs.
- Important symbols/configuration: `struct qmp` owns mapped message RAM, mailbox channel, waitqueue, tx mutex, clock hw, cooling devices, and debugfs dentries. Handshake offsets (`QMP_DESC_*`), protocol constants (`QMP_MAGIC`, `QMP_VERSION`, `QMP_STATE_UP/DOWN`), and fixed message size (`QMP_MSG_LEN=64`) define the ABI with firmware.
- Dependencies: mailbox framework, platform resources, DT `qcom,qmp` phandle consumers, thermal cooling registration, common clock provider, debugfs, and tracepoints from `trace-aoss.h`.
- Integration role: provides a reusable transport for other Qualcomm drivers, notably via exported `qmp_send()`, `qmp_get()`, `qmp_put()`. `qcom_stats.c` uses the same API for DDR stats sync on newer SoCs.
- Risks: hard-coded 64-byte message buffer silently limits formatted commands; handshake/open is timeout-based and assumes firmware register semantics; `qmp_cooling_devices_remove()` unconditionally iterates `QMP_NUM_COOLING_RESOURCES`, so cleanup depends on prior successful allocation/registration discipline.
- Study notes: the protocol is “length at offset, payload at offset+4”, acked by remote clearing the length word to zero. Debugfs commands are thin wrappers over textual QMP requests, useful for seeing the command vocabulary firmware expects.

## `sources/bpf-next/drivers/soc/qcom/qcom_gsbi.c`
- Purpose: configures GSBI blocks (General Serial Bus Interface) and optional ADM CRCI mux bits for older Qualcomm SoCs, then populates child devices.
- Important symbols/configuration: `GSBI_CTRL_REG` and `GSBI_PROTOCOL_SHIFT` program mode; `struct crci_config` plus SoC-specific `crci_*` tables describe TCSR bitmasks per GSBI instance. DT requires `cell-index` and `qcom,mode`; `qcom,crci` is optional.
- Dependencies: MMIO resource, enabled `iface` clock, optional `syscon-tcsr` regmap, DT compatibles for both GSBI block and TCSR syscon, and `dt-bindings/soc/qcom,gsbi.h` for mode values.
- Integration role: low-level setup stage before `of_platform_populate()` creates the bus children that actually implement UART/SPI/I2C functions.
- Risks: correctness is highly table-driven; wrong `cell-index`/compatible pairing writes incorrect TCSR mux bits. TCSR update failures are ignored because `regmap_update_bits()` return values are not checked in the loop.
- Study notes: SPI is special: it clears CRCI bits, while non-SPI modes set them. `wmb()` after register writes documents an ordering requirement before children use the block.

## `sources/bpf-next/drivers/soc/qcom/qcom_pd_mapper.c`
- Purpose: in-kernel Protection Domain mapper service that answers servreg/QMI queries mapping service names to protection-domain names and instance IDs.
- Important symbols/configuration: `struct qcom_pdm_domain_data` defines static domain/service topology; large `qcom_pdm_domains[]` DT match table selects SoC-specific domain arrays. Global singleton state lives in `__qcom_pdm_data` with refcounting across auxiliary-device users.
- Dependencies: QMI server infrastructure (`qmi_handle_init`, `qmi_add_server`, `qmi_send_response`), QRTR via qmi layer, OF machine matching, and message schemas from `pdr_internal.h`.
- Integration role: publishes the `SERVREG_LOC` server so remote clients can query available domains without a userspace daemon on supported platforms.
- Risks: service/domain database is compiled-in and SoC-specific, so unsupported or incomplete domain lists fall back to `-ENODEV`. `qcom_pdm_add_domain()` can partially populate services before later insertion failure; cleanup relies on global teardown rather than per-domain rollback.
- Study notes: every domain is auto-added to `tms/servreg`, then optionally to extra service names. `SERVREG_LOC_PFR_REQ` is only logged/rate-limited and always acknowledged successfully.

## `sources/bpf-next/drivers/soc/qcom/qcom_pdr_msg.c`
- Purpose: QMI element-info tables for Qualcomm protection-domain/servreg messages.
- Important symbols/configuration: exported `servreg_*_ei` arrays describe TLV layout, field sizes, optional flags, string bounds (`SERVREG_NAME_LENGTH`, `SERVREG_PFR_LENGTH`), and nested structs like `servreg_location_entry_ei`.
- Dependencies: generic QMI encoder/decoder layer in `qmi_encdec.c`, structure and constant definitions in `pdr_internal.h`, and `qmi_response_type_v01_ei`.
- Integration role: schema layer shared by PD mapper/server and PDR clients; it is the contract the generic QMI core uses to marshal/unmarshal these messages.
- Risks: these tables are ABI-critical; incorrect `elem_len`, `tlv_type`, or `array_type` breaks wire compatibility. There is no runtime self-validation beyond decode errors.
- Study notes: top-level response/result TLVs consistently reuse `qmi_response_type_v01_ei`; many request/response messages are very small and depend on QMI optional-flag conventions.

## `sources/bpf-next/drivers/soc/qcom/qcom_stats.c`
- Purpose: debugfs-only stats driver exposing SoC sleep stats, subsystem sleep stats from SMEM, and DDR stats from memory-mapped regions, with optional AOSS sync.
- Important symbols/configuration: `struct stats_config` drives SoC behavior: `stats_offset`, `ddr_stats_offset`, record count, dynamic RPM offset handling, and whether subsystem stats live in SMEM. Compatible table distinguishes legacy RPM vs RPMh layouts.
- Dependencies: debugfs/seq_file, SMEM (`qcom_smem_get`), QMP (`qmp_get`, `qmp_send`), ARM arch timer for live accumulated sleep adjustment, and mapped stats memory.
- Integration role: read-only observability surface for platform power behavior. On newer SoCs, it triggers AOSS DDR stat synchronization before reading.
- Risks: global `qcom_stats_qmp` is process-wide, not per-device; remove path does not `qmp_put()` the acquired handle; file names are derived from raw 4-byte stat identifiers and assume sane firmware contents.
- Study notes: `qcom_soc_sleep_stats_show()` reads raw structs from MMIO, while subsystem stats are fetched lazily from SMEM each read. DDR entries multiplex two encodings in the `name` field: LPM vs frequency stats.

## `sources/bpf-next/drivers/soc/qcom/qmi_encdec.c`
- Purpose: generic QMI TLV encoder/decoder plus common response schema export.
- Important symbols/configuration: recursive core functions `qmi_encode()`/`qmi_decode()` operate on `struct qmi_elem_info`; helper paths cover basic integer types, structs, strings, optional flags, and variable-length arrays. `QMI_COMMON_TLV_TYPE` response schema is exported as `qmi_response_type_v01_ei`.
- Dependencies: QMI header/type definitions from `<linux/soc/qcom/qmi.h>`, slab allocation, little-endian conversions, and callers supplying correct element-info arrays.
- Integration role: foundational marshaling library used by the QMI transport/interface and all Qualcomm QMI clients/servers in this subtree.
- Risks: pointer arithmetic is pervasive and assumes correct descriptors; malformed descriptors can cause decode failures or silent misencoding. String rules differ at top-level vs nested level, which is easy to misuse when defining schemas.
- Study notes: top-level elements are TLV-wrapped; nested struct fields are not. Optional fields are represented by adjacent `QMI_OPT_FLAG` entries and skipped with `skip_to_next_elem()`.

## `sources/bpf-next/drivers/soc/qcom/qmi_interface.c`
- Purpose: QRTR-backed QMI transport and transaction manager for clients and servers.
- Important symbols/configuration: `qmi_handle_init()` sets up socket, workqueue, receive buffer, IDR-backed transactions, lookup/service lists, and callbacks. Public APIs include `qmi_add_lookup`, `qmi_add_server`, transaction init/wait/cancel, handle release, and send helpers for request/response/indication.
- Dependencies: AF_QIPCRTR sockets, QRTR control packet format, workqueues, IDR, kernel send/recvmsg, and `qmi_encdec.c` for message encoding/decoding.
- Integration role: core messaging runtime beneath QMI-based drivers such as the PD mapper. It multiplexes control-plane discovery with data-plane request/response handling.
- Risks: `qmi_handle_release()` assumes `qmi->sock` is valid and dereferences it before lock; callers must not release partially initialized handles. `qmi_txn_wait()` always removes the transaction after completion/timeout, so handlers must finish before releasing the lock.
- Study notes: QRTR name service resets surface as `-ENETRESET`; the code recreates the socket, notifies clients, then re-registers lookups/services. Responses can either auto-decode into a transaction buffer or route through a handler.

## `sources/bpf-next/drivers/soc/qcom/ramp_controller.c`
- Purpose: programs Qualcomm Ramp Controller hardware with SoC-specific register sequences and enables/disables ramp up/down control.
- Important symbols/configuration: `struct qcom_ramp_controller_desc` packages per-SoC sequences for DFS, link, LMH, enable, and disable steps plus command register offset and counts. Only `qcom,msm8976-ramp-controller` is defined here.
- Dependencies: regmap MMIO backend, poll helpers, platform DT matching, and SoC-specific register programming tables.
- Integration role: early one-shot hardware initialization driver; once programmed, hardware runs autonomously.
- Risks: sequencing is entirely table-driven; wrong register values or counts can wedge hardware. There is no rollback if start fails midway. Remove path only runs disable sequence and logs failure.
- Study notes: there are two update mechanisms: root update polling (`rc_wait_for_update`) and config-element update with explicit ack bits (`rc_set_cfg_update`). `regmap_multi_reg_write()` pushes each SID block before per-SID trigger loops.

## `sources/bpf-next/drivers/soc/qcom/rmtfs_mem.c`
- Purpose: exposes reserved memory used by Qualcomm remote filesystem clients as character devices, optionally reassigning the memory to additional VMIDs through SCM.
- Important symbols/configuration: `struct qcom_rmtfs_mem` stores mapped base, physical range, client ID, cdev, and current SCM permission bitmap. Sysfs attributes expose physical address, size, and client ID. DT uses reserved-memory, `qcom,client-id`, optional `qcom,use-guard-pages`, and optional `qcom,vmid`.
- Dependencies: char-device core, reserved-memory lookup, `devm_memremap(..., MEMREMAP_WC)`, SCM memory assignment APIs, and user copy helpers.
- Integration role: gives userspace or cooperating components direct access to modem/rmtfs shared memory slices.
- Risks: read/write/mmap expose raw shared memory with minimal policy; correctness/security depends on DT ownership and SCM permissions. Pointer arithmetic on `void *base` relies on GNU C semantics common in kernel code.
- Study notes: guard-page support trims first/last 4 KiB before exposure. SCM reassignment grants RW to HLOS plus listed VMIDs and is reverted on remove if `perms` was set.

## `sources/bpf-next/drivers/soc/qcom/rpm-proc.c`
- Purpose: lightweight container driver for an RPM processor/subsystem node; optionally registers an SMD edge, then populates child devices.
- Important symbols/configuration: probe looks for child node `smd-edge`, calls `qcom_smd_register_edge()`, then `devm_of_platform_populate()`. Driver data stores the optional edge for teardown.
- Dependencies: qcom SMD edge API, OF child population, platform bus.
- Integration role: binds the RPM subsystem node and instantiates contained transport/peripheral drivers in the correct hierarchy.
- Risks: minimal logic; main failure mode is partial init if child population fails after edge registration, which is explicitly unwound.
- Study notes: this file is a glue driver, not a protocol implementation. It is arch-init registered, so it appears early.

## `sources/bpf-next/drivers/soc/qcom/rpm_master_stats.c`
- Purpose: debugfs reader for RPM “Master Stats v2” records, one file per named MSG RAM slice.
- Important symbols/configuration: `struct rpm_master_stats` is packed and mirrors firmware layout. DT requires parallel `qcom,master-names` strings and `qcom,rpm-msg-ram` phandles.
- Dependencies: debugfs/seq_file, OF address translation, direct MMIO mapping of shared MSG RAM.
- Integration role: manual-load diagnostics module exposing power transition counters/timestamps for RPM masters.
- Risks: debugfs is the only function, so probe intentionally fails on debugfs creation errors. Layout is fixed and unversioned in this file; mismatched firmware layout would print garbage.
- Study notes: resource mapping intentionally avoids platform-resource helpers because the memory is shared, referenced by phandle, and not necessarily owned solely by this device.

## `sources/bpf-next/drivers/soc/qcom/rpmh-internal.h`
- Purpose: internal data model and function declarations shared by RPMh controller and client implementation files.
- Important symbols/configuration: constants define TCS topology limits (`TCS_TYPE_NR`, `MAX_CMDS_PER_TCS`, `MAX_TCS_PER_TYPE`). Key structs are `tcs_group`, `rpmh_request`, `rpmh_ctrlr`, `rsc_ver`, and `rsc_drv`.
- Dependencies: `<soc/qcom/tcs.h>` for public request/command types, kernel bitmap/waitqueue primitives, and implementation files `rpmh-rsc.c`/`rpmh.c`.
- Integration role: private ABI between the transport/controller half and higher-level RPMh caching/flush logic.
- Risks: lock-order contract is documented here (`drv->lock` before `cache_lock`) and violations elsewhere would deadlock. Array sizes bound hardware assumptions.
- Study notes: comments are unusually valuable here; they explain lifetime rules for `tcs_group.req[]`, bitmap packing for sleep/wake slots, and PM-related semantics in `rsc_drv`.

## `sources/bpf-next/drivers/soc/qcom/rpmh-rsc.c`
- Purpose: low-level RPMh RSC controller driver that manages TCS hardware, IRQ completion, PM/genpd integration, and programming of active/sleep/wake/control requests.
- Important symbols/configuration: version-dependent register offset tables (`rpmh_rsc_reg_offset_ver_2_7`, `_ver_3_0`), helpers for TCS register addressing, `tcs_in_use` tracking, and key exported internals `rpmh_rsc_send_data`, `rpmh_rsc_write_ctrl_data`, `rpmh_rsc_invalidate`, `rpmh_rsc_write_next_wakeup`.
- Dependencies: cmd-db, TCS public types, CPU PM or genpd notifiers, IRQs, OF `qcom,tcs-offset` and `qcom,tcs-config`, and tracepoints from `trace-rpmh.h`.
- Integration role: hardware-facing half of RPMh; `rpmh.c` uses it to send active requests immediately and flush cached sleep/wake votes into controller TCSes.
- Risks: concurrency is subtle. Active transfers require interrupts enabled and careful `drv->lock` discipline; wake TCS borrowing for active transfers adds extra invalidation/IRQ-state complexity. Misparsed TCS config corrupts all later programming.
- Study notes: the file’s large hardware overview comment is essential context. Control flow splits cleanly: active-only uses AMC trigger/IRQ completion; sleep/wake merely populate controller memory for firmware/solver consumption.

## `sources/bpf-next/drivers/soc/qcom/rpmh.c`
- Purpose: higher-level RPMh client library implementing request caching, synchronous/asynchronous writes, batch handling, and sleep/wake flush logic.
- Important symbols/configuration: `DEFINE_RPMH_MSG_ONSTACK` creates stack-backed request wrappers; cache structures are `cache_req` and `batch_cache_req`. Public APIs are `rpmh_write_async`, `rpmh_write`, `rpmh_write_batch`, and `rpmh_invalidate`; `rpmh_flush()` is internal-exported to the controller side.
- Dependencies: `rpmh-internal.h`, completion/wait primitives, linked-list caches, and controller callbacks in `rpmh-rsc.c`.
- Integration role: consumer-facing abstraction over RPMh. It remembers sleep/wake votes, sends active votes immediately, and emits consolidated sleep/wake programming when the controller flushes.
- Risks: cache correctness depends on address uniqueness and `UINT_MAX` sentinel handling. Batch sleep/wake requests bypass per-address cache deduplication and live in a separate list, so callers must understand flush/invalidate semantics. Active batch timeout after partial send can leave in-flight completions targeting freed stack memory if late completions arrive, which the warning comments acknowledge.
- Study notes: wake requests are considered “complete” during flush (`wait_for_compl=true` only for wake in `send_single()`), reflecting hardware semantics. Dirty tracking only becomes meaningful once both sleep and wake values exist for a resource.

## `sources/bpf-next/drivers/soc/qcom/smd-rpm.c`
- Purpose: RPMsg/SMD-backed RPM request driver that sends resource requests to legacy RPM firmware and waits for acknowledgements/errors.
- Important symbols/configuration: on-wire structs are `qcom_rpm_header`, `qcom_rpm_request`, `qcom_rpm_message`; public API is `qcom_rpm_smd_write()`. Requests are capped to `<256` bytes total.
- Dependencies: RPMsg endpoint send/callback path, platform child population, and exported header `<linux/soc/qcom/smd-rpm.h>`.
- Integration role: transport bridge for older RPM-based Qualcomm systems, allowing child drivers to perform RPM resource writes through this endpoint.
- Risks: global static `msg_id` is not atomic but protected by the per-device mutex only if all callers share a device instance; callback parses concatenated RPM message records and assumes aligned lengths are sane. Error mapping is minimal (`resource does not exist` vs generic `-EINVAL`).
- Study notes: callback completes a single shared completion object, so requests are serialized by `rpm->lock`. The probe creates children below the RPMsg device’s OF node.

## `sources/bpf-next/drivers/soc/qcom/smem.c`
- Purpose: Qualcomm Shared Memory Manager implementing global/private SMEM heap discovery, allocation, lookup, free-space queries, virtual-to-physical translation, and socinfo helpers.
- Important symbols/configuration: core on-memory layouts are `smem_header`, `smem_ptable`, `smem_partition_header`, `smem_private_entry`, `smem_info`. Global singleton `__smem` starts at `-EPROBE_DEFER`. Version handling distinguishes legacy global heap (`SMEM_GLOBAL_HEAP_VERSION=11`) from partition-based global heap (`SMEM_GLOBAL_PART_VERSION=12`).
- Dependencies: hwspinlock, reserved-memory or `memory-region`, optional `qcom,rpm-msg-ram` extra region, ioremap of shared memory, socinfo registration, and consumers of exported SMEM APIs.
- Integration role: foundational shared-memory service for many Qualcomm drivers, including stats, SMP2P, and socinfo-related helpers.
- Risks: shared-memory structure parsing is security/robustness critical; many paths rely on firmware-populated metadata and use `WARN_ON` bounds checks. Global singleton design means remove/probe ordering matters for all consumers.
- Study notes: allocations are allocate-only and synchronized by a remote hwspinlock. Private partitions contain two growth directions: uncached entries grow upward from the header, cached entries grow downward from the end.

## `sources/bpf-next/drivers/soc/qcom/smem_state.c`
- Purpose: registry/lookup layer for named SMEM-backed state providers, exposing bit-update operations to clients via DT references.
- Important symbols/configuration: `struct qcom_smem_state` stores kref, orphan flag, OF node, private pointer, and ops. Public APIs are `qcom_smem_state_get/put`, devm variant, `qcom_smem_state_register/unregister`, and `qcom_smem_state_update_bits`.
- Dependencies: global list protected by `list_lock`, DT phandle parsing of `qcom,smem-states` and `qcom,smem-state-names`, and provider implementations such as SMP2P outbound entries.
- Integration role: indirection layer decoupling generic consumers from the underlying state transport.
- Risks: unregistered states remain findable until refs drop, using `orphan` to reject updates. Lookup returns `-EPROBE_DEFER` when not found, which is useful but can mask permanent configuration mistakes if callers do not distinguish errors.
- Study notes: provider matching is exact by `device_node *`, not by compatible or name. The ops surface is intentionally tiny: only `update_bits` is supported here.

## `sources/bpf-next/drivers/soc/qcom/smp2p.c`
- Purpose: Shared Memory Point-to-Point driver implementing one-word named channels between processors, with outbound state providers and inbound interrupt domains.
- Important symbols/configuration: on-wire/shared-memory ABI is `struct smp2p_smem_item` with `SMP2P_MAX_ENTRY=16`, fixed-name slots, version/features, and SSR bits. `struct smp2p_entry` models one named signal and may expose an IRQ domain or a `qcom_smem_state`.
- Dependencies: SMEM allocation/get APIs, mailbox or syscon IPC kick path, IRQ domains/nested IRQs, SMEM state registry, DT properties `qcom,smem`, `qcom,local-pid`, `qcom,remote-pid`, and child-node `qcom,entry-name`.
- Integration role: inter-processor notification/state fabric. Outbound entries become state providers for other drivers; inbound entries become 32-line virtual interrupt controllers.
- Risks: shared-memory negotiation/versioning is fragile and firmware-coupled. `qcom_smp2p_notify_in()` matches names by scanning new valid entries and assumes fixed-size names are well-formed enough for `strcmp()` after local copy. Remove/unwind clears `out->valid_entries` but does not reclaim SMEM allocation, consistent with SMEM’s allocate-only model.
- Study notes: version negotiation is asymmetric: local side initializes v2 unless remote already exposed a lower supported version. SSR acknowledgement is implemented purely through flag toggling and kicks, with cached bit state in `ssr_ack`.
