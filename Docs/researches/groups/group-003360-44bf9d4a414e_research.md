## `sources/bpf-next/drivers/target/target_core_user.c`
- Purpose: implements the `user` target backend (`tcmu`) for LIO/TCM, exposing a UIO shared-memory mailbox + command ring + data area so userspace can execute SCSI commands on behalf of the kernel target.
- Important symbols/config: `struct tcmu_dev` is the core per-device state; `struct tcmu_cmd` tracks in-flight/request-buffer state; `struct tcmu_tmr` carries task-management notifications; module params `global_max_data_area_mb`, `block_netlink`, `reset_netlink` control global page pressure and netlink recovery; configfs/device attrs expose `cmd_time_out`, `qfull_time_out`, `dev_config`, `dev_size`, `nl_reply_supported`, `free_kept_buf`, `reset_ring`, etc.
- Dependencies: tightly bound to target core (`se_device`, `se_cmd`, backend ops), UIO (`uio_register_device`, mmap fault handling), generic netlink (`TCM-USER` family for add/remove/reconfig/device-done notifications), xarray for page and command indexing, timers/workqueues for timeout and reclaim processing.
- Integration role: bridges kernel SCSI target requests into userspace by allocating data blocks, building `tcmu_cmd_entry` ring records, notifying userspace via UIO, handling completions back from shared memory, and reconfiguring device metadata via netlink/configfs.
- Risks: the file explicitly assumes malicious userspace and avoids trusting shared-memory offsets/sizes; correctness depends on strict lock ordering (`root_udev_mutex` before `cmdr_lock`), ring head/tail consistency, xarray command lifetime, and timeout/reset cleanup. KEEP_BUF, reclaim, and mmap page-fault races are carefully handled but are subtle failure surfaces.
- Study notes: follow the hot path `tcmu_queue_cmd()` -> `queue_cmd_ring()` -> userspace completion via `tcmu_irqcontrol()`/`tcmu_handle_completions()`. For memory-pressure behavior, read `find_free_blocks()` and `tcmu_blocks_release()`. For admin/recovery flows, inspect netlink helpers plus `tcmu_block_dev()` and `tcmu_reset_ring()`.

## `sources/bpf-next/drivers/target/target_core_xcopy.c`
- Purpose: provides SPC-4 XCOPY / RECEIVE COPY RESULTS support for generic TCM backends, implementing third-party copy by parsing XCOPY descriptors and issuing internal READ_16/WRITE_16 pass-through I/O.
- Important symbols/config: `struct xcopy_op` (from header) stores parsed operation state; `target_parse_xcopy_cmd()` validates parameter data; `target_xcopy_do_work()` chunks copies by backend limits; `xcopy_pt_cmd` and `xcopy_pt_tfo` emulate a fabric/session for internal pass-through commands.
- Dependencies: uses target core command/session helpers, SCSI protocol constants, workqueues, scatterlist allocation/mapping, and NAA identifier generation (`spc_gen_naa_6h_vendor_specific`) to resolve devices from XCOPY target descriptors.
- Integration role: sits above normal backend I/O and below initiator-visible XCOPY semantics, resolving source/destination devices reachable via the current session and translating copy requests into local read/write operations.
- Risks: only block-to-block segment descriptor `0x02` and target descriptor `0xe4` are supported; device lookup is limited to LUNs visible through the current session; mismatched block sizes abort the operation; error paths convert partial-copy failures into `COPY_ABORTED` style completion.
- Study notes: the parsing order matters: segment descriptors are parsed first to get `stdi/dtdi`, then target descriptors identify local/remote devices. The pass-through plumbing in `target_xcopy_setup_pt_cmd()` and `target_xcopy_issue_pt_cmd()` is the key to how XCOPY reuses normal target execution.

## `sources/bpf-next/drivers/target/target_core_xcopy.h`
- Purpose: declares XCOPY constants, the `struct xcopy_op` state object, RECEIVE COPY RESULTS capability constants, and exported entry points.
- Important symbols/config: fixed descriptor sizes (`XCOPY_HDR_LEN`, `XCOPY_TARGET_DESC_LEN`, `XCOPY_SEGMENT_DESC_LEN`), max transfer size (`XCOPY_MAX_BYTES`), origin enum (`XCOL_SOURCE_RECV_OP`, `XCOL_DEST_RECV_OP`), and RCR capability constants such as `RCR_OP_MAX_DESC_LIST_LEN`.
- Dependencies: includes target core base types and exposes APIs consumed by target core and `target_core_xcopy.c`.
- Integration role: defines the ABI and limits used by XCOPY parser/executor code.
- Risks: these constants directly shape protocol validation and buffer sizing; changing them would affect protocol compliance and workqueue chunking behavior.
- Study notes: `xcopy_op` mixes parsed protocol data with runtime scratch state (`xop_data_sg`, `xop_work`), so it is both parser output and execution context.

## `sources/bpf-next/drivers/target/tcm_fc/Kconfig`
- Purpose: Kconfig entry for the Fibre Channel target fabric plugin.
- Important symbols/config: `CONFIG_TCM_FC` is a tristate and depends on `LIBFC`.
- Dependencies: ties buildability to libfc support.
- Integration role: enables the TCM FC fabric module in kernel configuration.
- Risks: no additional selects/options here; runtime functionality relies on libfc and the rest of the TCM fabric stack.
- Study notes: very small surface; useful mainly for dependency mapping.

## `sources/bpf-next/drivers/target/tcm_fc/Makefile`
- Purpose: build recipe for the FC target fabric.
- Important symbols/config: links `tfc_cmd.o`, `tfc_conf.o`, `tfc_io.o`, `tfc_sess.o` into `tcm_fc.o` when `CONFIG_TCM_FC` is enabled.
- Dependencies: mirrors the module decomposition into command handling, configfs/fabric registration, I/O, and session management.
- Integration role: reveals the internal source split of the FC target implementation.
- Risks: none in logic; useful for locating responsibility boundaries.
- Study notes: the four object files map cleanly to protocol ingress, configfs, data path, and PRLI/session lifecycle.

## `sources/bpf-next/drivers/target/tcm_fc/tcm_fc.h`
- Purpose: shared declarations for the FC target fabric implementation.
- Important symbols/config: key structs are `ft_sess`, `ft_tport`, `ft_tpg`, `ft_lport_wwn`, and `ft_cmd`; `FT_SESS_HASH_BITS/SIZE` define the session hash; `TCM_FC_DEFAULT_TAGS` sizes per-session command preallocation.
- Dependencies: depends on libfc types (`fc_lport`, `fc_seq`, `fc_frame`) and target core types (`se_session`, `se_cmd`, `se_portal_group`).
- Integration role: defines the bridge objects between FC transport entities and target core concepts.
- Risks: `ft_cmd` embeds `se_cmd` and transport-specific state; lifetime errors here would affect protocol correctness. Session hashing is by `port_id`, so FC_ID churn or stale teardown must be handled carefully by implementation files.
- Study notes: `ft_cmd` is the central command envelope for the data path; `ft_tport` is the per-local-port hub that owns the RCU-protected session hash.

## `sources/bpf-next/drivers/target/tcm_fc/tfc_cmd.c`
- Purpose: handles incoming FCP command frames, task management requests, and FCP status / transfer-ready responses.
- Important symbols/config: `ft_recv_req()` dispatches frame types; `ft_recv_cmd()` allocates a pre-mapped `ft_cmd`; `ft_send_work()` parses the FCP command and submits it to target core; `ft_queue_status()` builds FCP responses; `ft_write_pending()` emits TX_RDY; `ft_send_tm()` translates FCP TMF bits to TCM TMR functions.
- Dependencies: relies on libfc frame/sequence APIs and target core submission/completion APIs (`target_init_cmd`, `target_submit`, `target_submit_tmr`).
- Integration role: this is the FC ingress path from received FCP_CMND frames into target core and the egress path for SCSI status/TMF responses back onto FC exchanges.
- Risks: allocation failures fall back to BUSY/TASK_SET_FULL; bidirectional commands are explicitly unsupported; command lifetime depends on tag-pool allocation and exchange ownership; abort handling sets `cmd->aborted` but much cleanup is deferred through response/free paths.
- Study notes: trace the normal read/write path through `ft_send_work()`, then into `ft_write_pending()` or `ft_queue_data_in()`/`ft_queue_status()`. TMF behavior is isolated in `ft_send_tm()` and `ft_queue_tm_resp()`.

## `sources/bpf-next/drivers/target/tcm_fc/tfc_conf.c`
- Purpose: configfs-facing fabric registration and object lifecycle for TCM FC.
- Important symbols/config: maintains global `ft_wwn_list` under `ft_lport_lock`; `ft_parse_wwn()`/`ft_format_wwn()` enforce FC WWN naming; `ft_add_wwn()` and `ft_add_tpg()` create configured target identities; `ft_fabric_ops` registers all fabric callbacks and attributes.
- Dependencies: uses configfs, target fabric registration, libfc provider registration, and lport notifier hooks.
- Integration role: binds configured WWNs/TPGs to runtime FC lports and exposes node ACL metadata such as `port_name`, `node_name`, and `tag`.
- Risks: only `tpgt_1` is accepted, which intentionally constrains topology; WWN parsing in strict mode requires canonical lower-case colon-separated names; teardown waits on `synchronize_rcu()` because session/tport lookups are RCU-based.
- Study notes: this file is the control plane. `ft_lport_find_tpg()` is the key join between configfs-defined WWNs and libfc runtime ports.

## `sources/bpf-next/drivers/target/tcm_fc/tfc_io.c`
- Purpose: implements FC data movement for reads and writes plus hardware-offload cleanup.
- Important symbols/config: `ft_queue_data_in()` fragments SCSI read data into FC frames, with optional LSO and skb page frags; `ft_recv_write_data()` copies incoming write payload into target SG buffers or handles DDP-offloaded completion; `ft_invl_hw_context()` invalidates DDP state.
- Dependencies: uses libfc frame/sequence APIs, target core execution (`target_execute_cmd`), and scatterlist/page mapping helpers.
- Integration role: this is the FC transport data plane connecting target core buffer ownership with FC frame payloads.
- Risks: several paths depend on frame control bits (`REL_OFF`, `SEQ_INIT`) and exact payload accounting; DDP/offload paths are particularly fragile because payload may bypass software copies and require explicit hardware invalidation on error or completion.
- Study notes: understand two modes separately: normal software copy path versus DDP path. `ft_queue_data_in()` also immediately falls through to `ft_queue_status()` after Data-In, which is important for response ordering.

## `sources/bpf-next/drivers/target/tcm_fc/tfc_sess.c`
- Purpose: manages FC target sessions (`ft_sess`) keyed by remote port ID, plus PRLI/PRLO interaction with libfc.
- Important symbols/config: `ft_tport_get()` creates/binds per-lport `ft_tport`; `ft_sess_get()` performs RCU hash lookup with kref acquisition; `ft_sess_create()` allocates target-core sessions; `ft_prli()` / `ft_prlo()` are libfc provider hooks; `ft_recv()` resolves the session and forwards frames to `ft_recv_req()`.
- Dependencies: relies on libfc remote-port callbacks, RCU + kref lifetime management, and target core session setup/teardown.
- Integration role: translates FC image-pair establishment into target-core session objects and keeps per-lport session hashes synchronized with fabric events.
- Risks: the code mixes mutex, RCU, and kref patterns; session teardown must avoid use-after-free across concurrent frame receive. `port_id` is set to `-1` on unhash, so callers must tolerate logically-dead sessions until refs drain.
- Study notes: PRLI is the important protocol entry: it decides whether the target role is enabled and whether a session is created. Follow `ft_sess_create()` into `target_setup_session()` to understand how transport-facing commands get preallocated.

## `sources/bpf-next/drivers/target/tcm_remote/Kconfig`
- Purpose: Kconfig entry for the virtual remote target fabric.
- Important symbols/config: `CONFIG_REMOTE_TARGET` tristate depends on `SCSI`.
- Dependencies: minimal build dependency.
- Integration role: gates compilation of a dummy/cluster metadata fabric.
- Risks: none in file; semantics come from implementation.
- Study notes: describes intended use clearly: representing peer-node TPG/ACL/LUN configuration, not active I/O transport.

## `sources/bpf-next/drivers/target/tcm_remote/Makefile`
- Purpose: build recipe for the remote target fabric.
- Important symbols/config: builds `tcm_remote.o` under `CONFIG_REMOTE_TARGET`.
- Dependencies: single-file module.
- Integration role: indicates a compact implementation.
- Risks: none.
- Study notes: useful only as build mapping.

## `sources/bpf-next/drivers/target/tcm_remote/tcm_remote.c`
- Purpose: implements a dummy TCM fabric used to model remote/peer target endpoints in configfs.
- Important symbols/config: `tcm_remote_make_wwn()` infers protocol from name prefixes (`naa.`, `fc.`, `0x`, `iqn.`); `tcm_remote_make_tpg()` allocates one of `TL_TPGS_PER_HBA` static TPG slots; `remote_ops` registers no-op command callbacks and simple port link/unlink hooks.
- Dependencies: target fabric core and configfs. No real transport/data-plane code is present.
- Integration role: exposes remote target WWNs/TPGs/LUN topology so TCM can represent clustered peers even though this fabric does not carry I/O.
- Risks: name parsing is prefix-based and permissive beyond length checks; TPG storage is a fixed array inside `tcm_remote_hba`, so state reuse depends on correct configfs lifecycle.
- Study notes: every command-related fabric op is a dummy returning success/void, which underscores that this module is metadata plumbing, not a transport backend.

## `sources/bpf-next/drivers/target/tcm_remote/tcm_remote.h`
- Purpose: declares the minimal data structures for the remote target fabric.
- Important symbols/config: `TCM_REMOTE_VERSION`, `TL_WWN_ADDR_LEN`, `TL_TPGS_PER_HBA`; `struct tcm_remote_hba` owns protocol ID, remote address string, fixed TPG array, and `se_wwn`.
- Dependencies: basic kernel and device types; paired with `tcm_remote.c`.
- Integration role: stores configfs-backed emulated remote target identity.
- Risks: fixed-size address/TPG limits are ABI-like constraints for this module.
- Study notes: the static `remote_hba_tpgs[]` explains why TPG creation is index-based rather than dynamically allocated.

## `sources/bpf-next/drivers/tc/Makefile`
- Purpose: build recipe for TURBOchannel bus support.
- Important symbols/config: builds `tc.o` and `tc-driver.o` under `CONFIG_TC`.
- Dependencies: splits bus core from driver-registration helpers.
- Integration role: shows the bus subsystem has a small two-file implementation.
- Risks: none.
- Study notes: use it to locate TC bus discovery vs generic driver APIs.

## `sources/bpf-next/drivers/tc/tc-driver.c`
- Purpose: provides generic TURBOchannel driver registration and device matching against the TC bus.
- Important symbols/config: exported `tc_register_driver()` / `tc_unregister_driver()` wrap driver core; `tc_match_device()` compares `name` and `vendor`; `tc_bus_type` defines the `tc` bus with `.match = tc_bus_match`.
- Dependencies: Linux driver core and `linux/tc.h`.
- Integration role: supplies the bus-side glue used by individual TC device drivers to bind against enumerated `tc_dev` instances.
- Risks: matching is exact string comparison on 8-byte PROM-derived names/vendors; no modalias or wildcard matching here.
- Study notes: very small API layer; most behavior is delegated to generic driver core once `tc_bus_type` is registered.

## `sources/bpf-next/drivers/tc/tc.c`
- Purpose: initializes the TURBOchannel bus, probes slots for module PROM signatures, allocates `tc_dev` objects, and registers discovered devices.
- Important symbols/config: global `tc_bus`; `tc_bus_add_devices()` scans each slot using old/new card offsets and PROM patterns; `tc_init()` populates bus resources, reserves memory, and triggers probing.
- Dependencies: architecture hooks from `linux/tc.h` / `asm/io.h` such as `tc_bus_get_info()`, `tc_get_speed()`, `tc_device_get_irq()`, plus driver core and resource management.
- Integration role: this is the platform discovery layer that creates the device objects later matched by `tc-driver.c`.
- Risks: hardware probing uses direct MMIO reads and assumes specific PROM signatures; device size is derived from firmware bytes and compared against slot/ext-slot capacities; `tc_init()` returns `0` even on setup failure, so probing failures do not abort boot.
- Study notes: the main logic is in `tc_bus_add_devices()`. Pay attention to how `resource.start/end` switch between normal and extended slot address spaces.

## `sources/bpf-next/drivers/tee/Kconfig`
- Purpose: top-level Kconfig for the generic TEE subsystem.
- Important symbols/config: `CONFIG_TEE` depends on ARM SMCCC, COMPILE_TEST, or AMD CPU support; selects `CRYPTO_LIB_SHA1`, `DMA_SHARED_BUFFER`, `GENERIC_ALLOCATOR`; enables `TEE_DMABUF_HEAPS` when DMA heap prerequisites exist; includes provider sub-Kconfigs.
- Dependencies: architecture and DMA-buf capabilities.
- Integration role: central feature gate for all TEE client/provider drivers.
- Risks: enabling `TEE` pulls in shared infrastructure even if only one backend is used.
- Study notes: useful for understanding why AMDTEE can build on x86 while OP-TEE is ARM-focused.

## `sources/bpf-next/drivers/tee/Makefile`
- Purpose: build recipe for TEE core and provider subdirectories.
- Important symbols/config: base `tee.o` is composed from `tee_core.o`, `tee_heap.o`, `tee_shm.o`, `tee_shm_pool.o`; subdirs are conditionally built for OP-TEE, AMDTEE, ARM TSTEE, and QCOMTEE.
- Dependencies: reflects separation between common TEE framework and vendor backends.
- Integration role: tells you what is framework code versus provider-specific code.
- Risks: none.
- Study notes: if tracing initialization or device registration, start in `tee_core.o` outside this manifest.

## `sources/bpf-next/drivers/tee/amdtee/Kconfig`
- Purpose: Kconfig entry for AMD’s TEE driver.
- Important symbols/config: `CONFIG_AMDTEE` defaults to module, depends on `CRYPTO_DEV_SP_PSP` and `CRYPTO_DEV_CCP_DD`.
- Dependencies: AMD PSP/CCP stack.
- Integration role: ensures the driver only builds when the platform secure processor support is present.
- Risks: backend is unusable without PSP command support.
- Study notes: dependency on PSP is reinforced throughout the implementation via `psp_tee_process_cmd()` and physical-address helpers.

## `sources/bpf-next/drivers/tee/amdtee/Makefile`
- Purpose: build recipe for the AMDTEE provider.
- Important symbols/config: links `core.o`, `call.o`, and `shm_pool.o` into `amdtee.o`.
- Dependencies: core/session logic, PSP call marshalling, and shared-memory pool management are split cleanly.
- Integration role: highlights the provider’s internal layers.
- Risks: none.
- Study notes: `call.c` is firmware protocol marshalling; `core.c` is Linux TEE-device integration.

## `sources/bpf-next/drivers/tee/amdtee/amdtee_if.h`
- Purpose: defines the host-to-secure-world ABI for AMDTEE; comments explicitly say these layouts must match the TEE side.
- Important symbols/config: `struct tee_operation`, `union tee_op_param`, memref/value parameter encodings, scatter/gather descriptors (`tee_sg_desc`, `tee_sg_list`), and command payload structs for map/unmap shared memory, load/unload TA, open/close session, invoke command.
- Dependencies: plain fixed-width integer types only, suitable for a firmware ABI contract.
- Integration role: this header is the serialization boundary between Linux and AMD secure OS.
- Risks: ABI drift is the major risk; sizes, alignment, and semantics must remain exactly synchronized with firmware. `TEE_MAX_SG_DESC` and `TEE_MAX_PARAMS` are hard limits that upstream code must respect.
- Study notes: this file is the best starting point for understanding what PSP commands in `call.c` are actually sending.

## `sources/bpf-next/drivers/tee/amdtee/amdtee_private.h`
- Purpose: internal AMDTEE state and helper declarations.
- Important symbols/config: `struct amdtee`, `amdtee_context_data`, `amdtee_session`, `amdtee_shm_data`, `amdtee_ta_data`; session IDs encode TA handle in low 16 bits and session index in high 16 bits via `set_session_id()`, `get_ta_handle()`, `get_session_index()`.
- Dependencies: TEE core APIs, mutex/spinlock/kref, and the firmware ABI header.
- Integration role: defines per-driver, per-context, per-session, and per-shared-memory bookkeeping used by `core.c`, `call.c`, and `shm_pool.c`.
- Risks: the bit-packed session ID format limits TA handle/session index ranges; session and SHM lists are protected by different locks, so callers must respect the intended lock domains.
- Study notes: the `amdtee_session` object is per-TA-within-context, not per-open-session; multiple logical sessions reuse one TA record and bitmap.

## `sources/bpf-next/drivers/tee/amdtee/call.c`
- Purpose: marshals Linux TEE operations into AMD PSP/TEE firmware commands and tracks TA refcounts globally.
- Important symbols/config: `tee_params_to_amd_params()` and `amd_params_to_tee_params()` convert parameter formats; `handle_load_ta()`, `handle_open_session()`, `handle_invoke_cmd()`, `handle_map_shmem()` wrap `psp_tee_process_cmd()` calls; global `ta_list` with `ta_refcount_mutex` prevents unloading a TA still referenced by contexts/sessions.
- Dependencies: PSP TEE command interface, AMD ABI structs, Linux TEE ioctl argument structs, and shared-memory buffer ID lookup.
- Integration role: this is the low-level firmware RPC layer below the generic TEE device ops in `core.c`.
- Risks: assumes memrefs map to stable `buf_id`s and that addresses/sizes are page-aligned for mapping/loading; error translation is partial, with many firmware failures mapped to generic communication or busy conditions. TA refcounting is global, so correctness depends on every open/close/unload path balancing calls.
- Study notes: parameter conversion is intentionally limited to four params and ignores `value.c`. Follow `handle_load_ta()` for the TA lifetime model: load, refcount, possibly unload on bookkeeping failure.

## `sources/bpf-next/drivers/tee/amdtee/core.c`
- Purpose: registers the AMDTEE client device with the generic TEE subsystem and implements context/session/shared-memory operations.
- Important symbols/config: `amdtee_open()` allocates per-context lists; `amdtee_open_session()` loads TA firmware from `/amdtee/<uuid>.bin`, allocates/finds an `amdtee_session`, opens a secure session, and assigns a bitmap slot; `amdtee_map_shmem()` / `amdtee_unmap_shmem()` coordinate buffer mapping; `amdtee_driver_init()` checks PSP TEE presence, configures SHM pool, allocates/registers `tee_device`.
- Dependencies: generic TEE core, firmware loading, PSP TEE status/process interfaces, and helpers from `call.c`/`shm_pool.c`.
- Integration role: this is the Linux-facing provider implementation that turns userspace/client TEE IOCTLs into firmware operations.
- Risks: `free_pages((u64)ta, ...)` in `amdtee_open_session()` assumes `ta`/`ta_size` were initialized by `copy_ta_binary()`, so early error handling deserves scrutiny; session-list and session-bitmap updates rely on separate mutex/spinlock layers; only one provider instance is tracked via global `drv_data`.
- Study notes: the session model is two-level: context-local `amdtee_session` per TA plus bitmap slots for logical sessions. The firmware blob naming scheme in `copy_ta_binary()` is operationally important.

## `sources/bpf-next/drivers/tee/amdtee/shm_pool.c`
- Purpose: implements a simple page-based `tee_shm_pool` for AMDTEE.
- Important symbols/config: `pool_op_alloc()` allocates zeroed pages, sets `kaddr/paddr/size`, then maps them into TEE; `pool_op_free()` unmaps and frees pages; `amdtee_config_shm()` returns a pool wired to these ops.
- Dependencies: generic TEE shared-memory pool API and AMDTEE SHM map/unmap helpers.
- Integration role: provides the backend allocator used by the TEE device for kernel/client shared memory.
- Risks: allocation ignores requested alignment beyond page alignment; map failure requires immediate local free and nulling of `shm->kaddr`.
- Study notes: intentionally minimal; all interesting policy is in the map/unmap callbacks rather than the allocator itself.

## `sources/bpf-next/drivers/tee/optee/Kconfig`
- Purpose: Kconfig entries for OP-TEE and selected optional features.
- Important symbols/config: `CONFIG_OPTEE` depends on `HAVE_ARM_SMCCC`, `MMU`, and tolerates RPMB being absent; `OPTEE_INSECURE_LOAD_IMAGE` allows loading BL32 firmware from the filesystem on ARM64 with explicit security warnings; `OPTEE_STATIC_PROTMEM_POOL` is enabled when protected-memory and dma-buf heap prerequisites exist.
- Dependencies: ARM secure monitor calling convention and MMU support.
- Integration role: exposes the main OP-TEE provider and opt-in platform/security variations.
- Risks: `OPTEE_INSECURE_LOAD_IMAGE` is explicitly security-sensitive.
- Study notes: this file signals the two major ABI implementations later initialized in `core.c`: SMC and FFA.

## `sources/bpf-next/drivers/tee/optee/Makefile`
- Purpose: build recipe for OP-TEE.
- Important symbols/config: links `core.o`, `call.o`, `notif.o`, `rpc.o`, `protmem.o`, `supp.o`, `device.o`, `smc_abi.o`, `ffa_abi.o`; adds include path for tracing in `smc_abi.o`.
- Dependencies: shows OP-TEE is decomposed into call marshaling, supplicant, RPC, notification, and ABI backends.
- Integration role: maps the provider’s internal architecture.
- Risks: none in file.
- Study notes: the presence of both `smc_abi.o` and `ffa_abi.o` matches the dual registration path in `core.c`.

## `sources/bpf-next/drivers/tee/optee/call.c`
- Purpose: implements OP-TEE session/call/cancel logic, call-queue thread arbitration, shared-memory argument caching, and memory-type validation helpers.
- Important symbols/config: `optee_call_queue` helpers manage secure-world thread availability with optional reserved system-thread behavior; `optee_shm_arg_cache` caches argument buffers in shared memory; `optee_open_session()`, `optee_invoke_func()`, `optee_cancel_req()`, and `optee_close_session_helper()` marshal `optee_msg_arg` calls through backend-specific ops.
- Dependencies: generic TEE core, OP-TEE private ops (`to_msg_param`, `do_call_with_arg`, `from_msg_param`), shared-memory allocation, and ARM page attribute inspection for `optee_check_mem_type()`.
- Integration role: this is the common call path used by both OP-TEE ABIs once a `struct optee` instance is registered.
- Risks: correctness depends on coordinating cached arg buffers, session lists, and thread accounting; system-session reservation logic is subtle and can starve normal work if mishandled. Memory-type checks are architecture-specific and reject non-normal user mappings.
- Study notes: the best entry points are `optee_get_msg_arg()` for buffer lifecycle and `optee_cq_wait_init()`/`optee_cq_wait_final()` for secure-thread scheduling semantics.

## `sources/bpf-next/drivers/tee/optee/core.c`
- Purpose: common OP-TEE provider initialization/teardown plus RPMB/bus-scanning helpers.
- Important symbols/config: `optee_core_init()` registers RPMB interface callbacks, then attempts both SMC and FFA ABI registrations; `optee_open()` initializes per-context data and enforces single supplicant context; `optee_remove_common()` tears down devices, notifications, arg cache, pools, and supplicant state; sysfs attribute `rpmb_routing_model` reports `"kernel"` vs `"user"`.
- Dependencies: TEE core, RPMB subsystem, workqueues, notifier chains, OP-TEE ABI-specific registration functions, and device enumeration support.
- Integration role: owns provider-global lifecycle and shared facilities around whichever transport ABI succeeds.
- Risks: OP-TEE is intentionally disabled in kdump kernels due to secure-world suspended-thread recovery issues; teardown ordering matters because devices must be unregistered before freeing shared resources.
- Study notes: this file is the top of the OP-TEE stack. The dual `smc_abi_rc` / `ffa_abi_rc` flow is central to how runtime binding works.

## `sources/bpf-next/drivers/tee/optee/device.c`
- Purpose: discovers pseudo-TA-advertised client devices and registers them on the Linux TEE bus.
- Important symbols/config: `__optee_enumerate_devices()` opens a client context, opens the device-enumeration PTA session, fetches UUID lists via `PTA_CMD_GET_DEVICES_*`, allocates kernel SHM, and registers `tee_client_device` instances named `optee-ta-<uuid>`; devices discovered via `PTA_CMD_GET_DEVICES_SUPP` get a `need_supplicant` sysfs file.
- Dependencies: generic TEE client API, UUID handling, TEE bus/device registration, and the OP-TEE device-enumeration PTA.
- Integration role: turns secure-world advertised services into Linux device objects that other kernel drivers can bind to.
- Risks: enumeration treats missing PTA as non-fatal; errors from invoke are collapsed to `-EINVAL` except for storage/RPMB absence (`-ENODEV`). Cleanup relies on unregistering devices by name prefix.
- Study notes: this is a pure discovery layer. The two-stage buffer sizing via `TEEC_ERROR_SHORT_BUFFER` style behavior in `get_devices()` is the key protocol pattern.
