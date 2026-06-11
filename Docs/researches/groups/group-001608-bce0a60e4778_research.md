## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_8_ppt.h`
Purpose: ASIC-specific SMU 15.0.8 header defining PPT/metrics layout and size limits for a new AMD GPU family.

Important symbols/configuration:
- Size constants such as `SMU_15_0_8_MAX_XCC`, `SMU_15_0_8_MAX_HBM_STACKS`, `SMU_15_0_8_MAX_JPEG` drive array dimensions and ABI expectations.
- `PPTable_t` is a compact power/clock/thermal capability table with per-domain limits and `init` state.
- `smu_v15_0_8_set_ppt_funcs(struct smu_context *smu)` is the entry point wiring this ASIC into the SMU backend.
- Under `SWSMU_CODE_LAYER_L2`, large field-list macros define three packed metrics classes via `DECLARE_SMU_METRICS_CLASS`: GPU metrics, GPU-board temperature metrics, and baseboard temperature metrics.

Dependencies:
- Pulls in `smu_cmn.h` for metrics encoding macros and class generation.
- Relies on common SMU/AMDGPU metric attribute/type/unit IDs from the common layer.

Integration role:
- This is mostly schema/ABI definition: other code can instantiate these metric classes and expose firmware metrics with explicit revisioned headers.
- The macro-based field lists avoid hand-writing packed structs and init functions.

Risks:
- Array bound mistakes are ABI bugs here; constants must match firmware exactly.
- Conditional compilation means some consumers may not see the metrics classes unless the right SMU layer macro is set.

Study notes:
- The metrics macros encode both metadata (`*_ftype`) and value storage per field.
- New sensor classes appear board/system oriented, beyond the usual GPU-only telemetry.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu_cmn.c`
Purpose: common SMU messaging/feature/table utilities shared across AMDGPU SMU backends.

Important symbols/configuration:
- `smu_msg_v1_ops` implements the V1 mailbox protocol: send, wait, decode, debug-send.
- `smu_msg_v1_send_msg()` is the core state machine: mapping lookup, VF filtering, RAS gating, pre-poll, send, post-poll, error handling, optional out-arg readback.
- `smu_msg_v1_decode_response()` maps firmware response codes to Linux `-errno`.
- `smu_cmn_to_asic_specific_index()` translates common enums to ASIC-specific message/clock/feature/table/workload IDs.
- Feature helpers: `smu_cmn_feature_is_supported`, `smu_cmn_feature_is_enabled`, `smu_cmn_feature_update_enable_state`, `smu_cmn_set_pp_feature_mask`.
- Table helpers: `smu_cmn_update_table_read_arg`, `smu_cmn_get_metrics_table`, `smu_cmn_write_pptable`, `smu_cmn_write_watermarks_table`.

Dependencies:
- Uses `amdgpu.h`, `amdgpu_smu.h`, `soc15_common.h`, MMIO accessors `RREG32/WREG32`, RAS helpers, SR-IOV checks, and sysfs formatting helpers.
- Depends on `struct smu_context`, `smu_msg_ctl`, mapping arrays, and per-ASIC `ppt_funcs`.

Integration role:
- Central glue between generic power-management code and per-ASIC SMU implementations.
- Also provides user-visible formatting for DPM/PCIe/sysfs reporting and firmware version caching.

Risks:
- Message sequencing is sensitive to firmware hang state and mailbox reuse; incorrect locking or async usage can corrupt command flow.
- `smu_cmn_set_pp_feature_mask()` casts `feature_mask.bits` to `uint64_t *`; that assumes layout/size compatibility.
- Metrics cache is only 1 ms; callers relying on stronger freshness/stability must handle that explicitly.

Study notes:
- RAS-priority filtering is prominent: non-priority messages are blocked during fatal error handling.
- VF behavior is intentionally permissive: unsupported mailbox messages are dropped with success in some paths.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu_cmn.h`
Purpose: public common SMU header exposing messaging, table, feature, DPM, and metrics-construction utilities.

Important symbols/configuration:
- Declares `smu_msg_v1_ops`, `smu_msg_wait_response()`, `smu_msg_send_async_locked()`.
- Init macros like `smu_cmn_init_soft_gpu_metrics`, `smu_cmn_init_baseboard_temp_metrics`, etc. fill metric headers with `0xFF` defaults and revision fields.
- `DECLARE_SMU_METRICS_CLASS` generates packed metric structs plus inline init routines.
- `pcie_gen_to_speed()` uses exported `link_speed[]`.
- The `smu_cmn_update_table(...)` macro wraps `smu_cmn_update_table_read_arg(..., NULL, ...)`.

Dependencies:
- Includes `amdgpu_smu.h`; many declarations depend on SMU enums, table IDs, and metric header types from broader AMDGPU code.

Integration role:
- Shared contract between common SMU implementation and ASIC-specific headers like `smu_v15_0_8_ppt.h`.
- Provides the macro language that turns metric field lists into ABI-stable packed structures.

Risks:
- The metrics macros embed metadata fields adjacent to values, so any consumer assuming plain-value-only layout would be wrong.
- Layered `#if defined(SWSMU_CODE_LAYER_*)` guards affect symbol visibility and compile layering.

Study notes:
- The metrics scheme is self-describing: every field gets an encoded attribute descriptor plus storage.
- This header is both API surface and code generator.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu_internal.h`
Purpose: L1-only dispatch header that turns `smu->ppt_funcs` function pointers into concise helper macros.

Important symbols/configuration:
- Core macro `smu_ppt_funcs(intf, ret, smu, args...)` handles null checks and default return values.
- Dozens of wrapper macros map common SMU operations to per-ASIC callbacks, e.g. `smu_init_microcode`, `smu_write_pptable`, `smu_feature_get_enabled_mask`, `smu_set_config_table`, `smu_get_ras_smu_drv`.

Dependencies:
- Includes `amdgpu_smu.h`; depends entirely on `struct smu_context` and its `ppt_funcs` vtable.

Integration role:
- Keeps upper-layer power-management code mostly callback-agnostic.
- Encodes default fallback behavior per operation (`0`, `-EINVAL`, `-EOPNOTSUPP`, `false`).

Risks:
- Macro wrappers obscure control flow and type checking.
- Fallback return values vary; callers must know whether missing backend support is treated as success, invalid, or unsupported.

Study notes:
- This file is a thin adapter layer, not logic-heavy, but it defines the effective SMU backend surface.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/Makefile`
Purpose: top-level build orchestration for AMDGPU RAS components.

Important symbols/configuration:
- `AMD_GPU_RAS_MGR` defaults to `ras_mgr` if unset.
- Adds include paths for `rascore` and the selected manager subdir.
- `RAS_LIBS = $(AMD_GPU_RAS_MGR) rascore`, then includes each subordinate `Makefile` via `AMD_RAS`.

Dependencies:
- Requires `AMD_GPU_RAS_FULL_PATH` to be set by the surrounding build system.

Integration role:
- Lets the RAS stack be split into a reusable core (`rascore`) plus manager/front-end layer (`ras_mgr`).

Risks:
- Build depends on external make variables being populated correctly.
- Manager selection is string-based and can silently switch compiled object sets.

Study notes:
- This is a composition Makefile, not an object list itself.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/Makefile`
Purpose: object list for the AMDGPU-specific RAS manager layer.

Important symbols/configuration:
- `RAS_MGR_FILES` includes system-facing manager, command, process, EEPROM I2C, MP1, NBIO, and VF support objects.
- Appends prefixed paths into `AMD_GPU_RAS_FILES`.

Dependencies:
- Consumed by the parent RAS `Makefile`.

Integration role:
- Defines the concrete front-end compiled on top of `rascore`.

Risks:
- File ordering can matter for readability but not usually for Kbuild linkage; missing objects here would silently drop features.

Study notes:
- Manager layer spans both physical and SR-IOV paths.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_cmd.c`
Purpose: AMDGPU manager-side extensions around the generic RAS command interface, especially error injection and framebuffer address services.

Important symbols/configuration:
- `amdgpu_ras_inject_error()` validates UMC inject addresses, rejects already-retired pages, converts local to XGMI-global addresses when needed, then delegates to `rascore_handle_cmd`.
- `amdgpu_ras_trigger_error_prepare/end()` temporarily disables DF C-state and XGMI PLPD around `XGMI_WAFL` injections.
- `amdgpu_ras_get_ras_safe_fb_addr_ranges()` exports memory partition ranges.
- `ras_translate_fb_address()` and `amdgpu_ras_translate_fb_address()` translate between SOC physical and bank-address forms.
- `amdgpu_ras_submit_cmd()` is the manager entry: VF dispatch, ready checks, reset wait loop, manager-local command handling, fallback to rascore, output-size validation.

Dependencies:
- Uses AMDGPU DPM hooks, XGMI topology, memory partition info, VF path via `amdgpu_virt_ras_handle_cmd()`, and core translation helpers from `ras_cmd.c`.

Integration role:
- Extends generic RAS commands with manager/device-specific policy and validation before invoking rascore or VF transport.

Risks:
- `amdgpu_ras_trigger_error_prepare/end()` ignore most return codes and always return `0`; policy failures are downgraded to warnings.
- `amdgpu_ras_submit_cmd()` waits up to 60 seconds for reset exit via `msleep(1000)` loop, which is simple but coarse.
- Output buffer overrun is caught only after command execution.

Study notes:
- This layer is where injection becomes operationally aware of GPU/XGMI/runtime state.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_cmd.h`
Purpose: header for AMDGPU-specific command IDs and memory-FD translation request/response structures.

Important symbols/configuration:
- Defines AMDGPU-private ID range with `RAS_CMD__TRANSLATE_MEMORY_FD`.
- Declares `ras_cmd_translate_memory_fd_req/rsp`.
- Declares `amdgpu_ras_handle_cmd()` and `amdgpu_ras_submit_cmd()`.

Dependencies:
- Includes `ras.h`, so it builds on the common rascore command/type system.

Integration role:
- Small extension point for manager-local commands beyond the common RAS interface.

Risks:
- The translate-memory-FD structures are declared here but not implemented in the visible C files, so consumers must not assume support from this subset alone.

Study notes:
- This header is sparse; most manager command behavior lives in `amdgpu_ras_cmd.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_eeprom_i2c.c`
Purpose: EEPROM backend for RAS bad-page data over I2C.

Important symbols/configuration:
- `ras_eeprom_i2c_config()` derives the EEPROM base address from Atom firmware if available, otherwise hardcodes certain MP1 IP versions to `0x40000`.
- `ras_eeprom_i2c_xfer()` performs paged EEPROM reads/writes using `i2c_transfer()`, handling address bytes, page-boundary-limited writes, and 10 ms write-cycle sleeps.
- `amdgpu_ras_eeprom_i2c_sys_func` exports function pointers to rascore.

Dependencies:
- Uses Atom firmware query `amdgpu_atomfirmware_ras_rom_addr`, IP-version matching, Linux I2C APIs, and rascore’s `ras_eeprom_sys_func`.

Integration role:
- Supplies persistent storage transport for rascore EEPROM logic.

Risks:
- Write path uses fixed `msleep(10)` instead of ACK polling, so performance is conservative.
- Address normalization from VBIOS assumes the documented 8-bit wire-format semantics.
- Transfer return is partial-byte count on short success-like behavior, so callers must handle nonnegative partials carefully.

Study notes:
- The comments clearly document the 19-bit EEPROM address model and why `MAKE_I2C_ADDR` uses top address bits.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_eeprom_i2c.h`
Purpose: header exposing the AMDGPU I2C EEPROM backend descriptor.

Important symbols/configuration:
- Exports `amdgpu_ras_eeprom_i2c_sys_func`.

Dependencies:
- Includes `ras.h` for `struct ras_eeprom_sys_func`.

Integration role:
- Lets manager init wire this EEPROM implementation into rascore config.

Risks:
- None beyond the backend implementation itself.

Study notes:
- Minimal adapter header.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mgr.c`
Purpose: top-level AMDGPU unified RAS manager: creation, config, lifecycle, interrupt routing, reset hooks, and command entrypoints.

Important symbols/configuration:
- Config builders initialize ACA, EEPROM, MP1, NBIO, PSP, and UMC sub-configs inside `ras_core_config`.
- `amdgpu_ras_mgr_create_ras_core()` fills IP versions and support flags, then calls `ras_core_create`.
- `amdgpu_ras_mgr_sw_init/hw_init` enable unified RAS only on specific hardware (`MP0 13.0.14` or debug flag), allocate manager state, init rascore, process handling, and VF support.
- Interrupt handlers (`*_handle_fatal_interrupt`, `*_handle_controller_interrupt`, `dispatch_interrupt`) bridge hardware events into rascore/process logic and sequence-number generation.
- `amdgpu_ras_mgr_handle_ras_cmd()` wraps command buffer allocation and submission.
- Other helpers expose RMA status, retired-address checks, NPS mode, EEPROM watermark, reset flow.

Dependencies:
- Heavy dependency on `rascore`, `amdgpu_reset`, `amdgpu_xgmi`, DPM helpers, VF helpers, PSP context, IP-version helpers.

Integration role:
- Main AMDGPU-facing façade around the reusable rascore subsystem.
- Decides when unified RAS exists at all and how it is wired to driver lifecycle.

Risks:
- `amdgpu_ras_mgr_handle_ras_cmd()` copies `input_size` bytes into a fixed page-sized context without visible local bound check.
- Several init helper return values are ignored in `amdgpu_ras_mgr_create_ras_core()`; unsupported MP1/NBIO configs may only surface later.
- Enablement gating is narrow and hardware-version based.

Study notes:
- There are two “ready” concepts: manager-local `ras_is_ready` plus rascore readiness.
- XGMI hive sharing is used for event manager state.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mgr.h`
Purpose: public manager header defining manager state and AMDGPU-visible RAS manager APIs.

Important symbols/configuration:
- `enum ras_ih_type` distinguishes controller/consumer/fatal interrupt origins.
- `struct ras_ih_info` carries either an IV entry or poison-consumption callback data.
- `struct amdgpu_ras_mgr` stores `ras_core`, delayed work, event manager, VF command state, readiness flags, pause/completion state.
- Declares lifecycle, interrupt, command, reset, and query helpers.

Dependencies:
- Includes `ras.h` and `amdgpu_ras_process.h`.

Integration role:
- Main header other AMDGPU subsystems would include to interact with unified RAS manager services.

Risks:
- Header exposes internal state structure directly, so layout changes have wide compile impact.

Study notes:
- The manager caches `last_poison_consumption_seqno` to de-duplicate sequence handling.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mp1_v13_0.c`
Purpose: MP1/SMU transport adapter for RAS operations on MP1 IP v13.0 variants.

Important symbols/configuration:
- `pmfw_eeprom_msgs[]` maps rascore EEPROM commands to SMU message IDs.
- `mp1_v13_0_get_valid_bank_count()` and `mp1_v13_0_dump_valid_bank()` read ACA bank data through SMU messages.
- `mp1_v13_0_eeprom_send_msg()` forwards EEPROM-related SMU messages.
- `mp1_v13_0_get_ras_enabled_mask()` exposes firmware feature presence (`SMU_FEATURE_HROM_EN_BIT`).
- All SMU accesses are guarded by `down_read_trylock(&adev->reset_domain->sem)`.

Dependencies:
- Uses `amdgpu_smu_ras_send_msg`, `amdgpu_smu_ras_feature_is_enabled`, SMU message enums, and reset-domain synchronization.

Integration role:
- rascore’s MP1 backend for this IP version.

Risks:
- Returns `-RAS_CORE_GPU_IN_MODE1_RESET` when reset lock cannot be acquired; callers must treat that specially.
- `pmfw_eeprom_msgs[index]` assumes valid enum indexing.

Study notes:
- Register dumps are assembled from two 32-bit reads into a 64-bit value.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mp1_v13_0.h`
Purpose: header exporting the MP1 v13.0 rascore backend descriptor.

Important symbols/configuration:
- Exports `amdgpu_ras_mp1_sys_func_v13_0`.

Dependencies:
- Includes `ras.h`.

Integration role:
- Used by manager config init to select the correct MP1 backend.

Risks:
- None in the header itself.

Study notes:
- Pure registration header.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`
Purpose: NBIO backend registering RAS-related interrupts for NBIO v7.9 hardware.

Important symbols/configuration:
- Dummy irq set/process functions exist for `ras_controller_irq` and `ras_err_event_athub_irq`; comments explain hardware BIF-ring bugs mean the handlers should never fire.
- `nbio_v7_9_init_ras_controller_interrupt()` and `nbio_v7_9_init_ras_err_event_athub_interrupt()` register source IDs with `amdgpu_irq_add_id`.
- `amdgpu_ras_nbio_sys_func_v7_9` exports the backend.

Dependencies:
- Uses NBIO offset/mask/source-id headers and AMDGPU IRQ registration APIs.

Integration role:
- Provides rascore with interrupt-registration hooks for this NBIO IP.

Risks:
- The code knowingly registers interrupts whose process callbacks are effectively placeholders due to hardware bugs.
- No explicit unregister path is visible here.

Study notes:
- “set irq state” in rascore terms is actually “init and register source” here.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.h`
Purpose: header exporting NBIO v7.9 RAS backend registration data.

Important symbols/configuration:
- Exports `amdgpu_ras_nbio_sys_func_v7_9`.

Dependencies:
- Relies on `struct ras_nbio_sys_func` from included contexts.

Integration role:
- Selected by manager init for NBIO 7.9.x devices.

Risks:
- None in the header itself.

Study notes:
- Minimal backend declaration.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_process.c`
Purpose: AMDGPU-side runtime processing of RAS events, especially deferred bad-page retirement and interrupt-to-request conversion.

Important symbols/configuration:
- `ras_process_retire_page_dwork()` retries around reset/recovery and calls `ras_umc_handle_bad_pages`.
- `amdgpu_ras_process_init/fini()` manage delayed work and completion state.
- `amdgpu_ras_process_handle_umc_interrupt()` queues a deferred interrupt request into rascore.
- `amdgpu_ras_process_handle_unexpected_interrupt()` marks FED and triggers GPU reset.
- `amdgpu_ras_process_handle_consumption_interrupt()` builds a `ras_event_req`, manages poison-consumption sequence numbers, and enqueues the request.
- `pre_reset/post_reset` pause processing, wait for completion, flush work, then resume.

Dependencies:
- Uses delayed work, completion APIs, reset/recovery state, SR-IOV poison callback hooks, and rascore process helpers.

Integration role:
- Operational bridge from manager interrupt paths to rascore’s event-processing machinery.

Risks:
- Sequence-number correction logic for poison consumption is subtle and depends on FIFO behavior.
- `flush_delayed_work()` in fini/reset paths may block on ongoing work.

Study notes:
- The pause model is explicit: `is_paused` plus `ras_event_done` completion bounds reset interactions.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_process.h`
Purpose: header exposing AMDGPU-side RAS processing helpers.

Important symbols/configuration:
- Declares init/fini, interrupt handlers, process begin/end, and reset hooks.

Dependencies:
- Includes rascore `ras_process.h` plus manager header.

Integration role:
- Shared interface between manager core and system notifier paths.

Risks:
- Circular include sensitivity exists because it includes `amdgpu_ras_mgr.h` while that header also includes this one.

Study notes:
- Only API surface; all logic is in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_sys.c`
Purpose: AMDGPU implementation of rascore’s system callback table.

Important symbols/configuration:
- `amdgpu_ras_sys_event_notifier()` handles rascore events such as bad-page detection, poison consumption, RMA, fatal error, HBM bad-page/channel updates, reset, and process begin/end.
- `amdgpu_ras_sys_gen_seqno()` allocates sequence numbers, sharing event state across XGMI hives when present.
- `amdgpu_ras_sys_detect_fatal_event()` invokes global RAS ISR, logs a fatal seqno, and triggers unexpected-interrupt handling.
- Memory accessors `amdgpu_ras_sys_get_gpu_mem()/put_gpu_mem()` expose PSP-related buffers to rascore.
- `amdgpu_ras_sys_gpu_reset_lock()` abstracts reset semaphore control.

Dependencies:
- Uses AMDGPU reset/RAS/DPM/PSP/XGMI facilities and feeds them into `struct ras_sys_func`.

Integration role:
- This is the key host-environment adapter rascore needs to remain AMDGPU-driver-agnostic.

Risks:
- `put_gpu_mem()` is a no-op; lifetime/cleanup responsibilities stay elsewhere.
- Fatal-event seqno handling reuses last seqno during recovery, which callers must understand.

Study notes:
- Event notification is the primary coupling point between generic rascore and driver-specific side effects.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_virt_ras_cmd.c`
Purpose: SR-IOV/VF-side transport and local caching for unified RAS commands executed remotely.

Important symbols/configuration:
- `amdgpu_virt_ras_get_cmd_shared_mem()` locates shared telemetry/cmd buffers inside reserved VRAM regions and computes guest physical addresses.
- `amdgpu_virt_ras_remote_ioctl_cmd()` serializes a `ras_cmd_ctx` into shared memory, sends a remote command, and copies results back under `remote_access_lock`.
- Local VF handlers add convenience behaviors for CPER snapshot/records and block ECC status, with batch caching in `batch_mgr`.
- Auto-update support for `GET_ALL_BLOCK_ECC_STATUS` is configured via `RAS_CMD__SET_CMD_AUTO_UPDATE`.
- `amdgpu_virt_ras_sw_init/hw_init/...` manage per-VF transport state.

Dependencies:
- Uses SR-IOV telemetry layout types, reserved VRAM bookkeeping, remote-send hooks, user-copy helpers, and manager command reentry.

Integration role:
- Makes unified RAS features usable in VFs by tunneling commands to PF/firmware-managed shared memory.

Risks:
- Shared-memory address derivation depends on two possible reserved VRAM bases and pointer ordering assumptions.
- `copy_to_user()` is done after remote fetch/build; failure collapses to generic error.
- Auto-update state is local and reset-sensitive.

Study notes:
- This file mixes transport, caching, and some user-facing formatting logic; it is more than a thin RPC stub.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_virt_ras_cmd.h`
Purpose: header defining VF RAS transport state and helper APIs.

Important symbols/configuration:
- `remote_batch_trace_mgr`, `amdgpu_virt_shared_mem`, `vram_blocks_ecc`, `amdgpu_virt_ras_cmd` describe cached remote state and synchronization.
- Declares VF lifecycle, command handling, remote-uniras enablement, and address-conversion helpers.

Dependencies:
- Includes `ras.h` and relies on rascore command/log structs.

Integration role:
- Private manager-side VF support interface.

Risks:
- Exposes mutable transport state directly.

Study notes:
- `remote_access_lock` serializes use of shared command memory.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/ras_sys.h`
Purpose: low-level AMDGPU-specific support macros/utilities used by rascore and manager code.

Important symbols/configuration:
- Logging wrappers `RAS_DEV_ERR/WARN/INFO/DBG` route through `dev_*` when a device is available, else `printk`.
- MMIO helper macros `RAS_DEV_RREG32_SOC15` / `RAS_DEV_WREG32_SOC15`.
- Instance/mask translation helpers `RAS_GET_INST` and `RAS_GET_MASK`.
- Small wrappers around radix-tree deletion and `wait_event_interruptible_timeout`.
- Exports `amdgpu_ras_sys_fn`.

Dependencies:
- Includes kernel print/mempool headers and `amdgpu.h`.

Integration role:
- Common portability layer for rascore code compiled inside the AMDGPU driver.

Risks:
- Macros cast `device`/`dev` to `struct amdgpu_device *`; misuse with wrong pointer types would be unsafe.
- MMIO helpers assume SOC15 layout conventions.

Study notes:
- This header is foundational infrastructure for the new rascore codebase.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/Makefile`
Purpose: object list for the reusable rascore subsystem.

Important symbols/configuration:
- `RAS_CORE_FILES` enumerates core modules: core, MP1, ACA, EEPROM, UMC, command, GFX, process, NBIO, logging, CPER, PSP, firmware EEPROM.
- Appends fully prefixed paths into `AMD_GPU_RAS_FILES`.

Dependencies:
- Included from the higher-level RAS build.

Integration role:
- Defines the generic portion of unified RAS, independent of AMDGPU manager glue.

Risks:
- Build completeness is driven entirely by this list.

Study notes:
- rascore is sizable and spans error collection, persistence, translation, and reporting.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras.h`
Purpose: central rascore public header defining IDs, config structs, callback vtables, core context, and API surface.

Important symbols/configuration:
- Core enums define block IDs, error types, seqno types/FIFOs, notify events, GPU status flags, firmware EEPROM commands.
- Callback tables: `ras_mp1_sys_func`, `ras_eeprom_sys_func`, `ras_nbio_sys_func`, `ras_psp_sys_func`, `ras_sys_func`.
- `ras_core_config` collects IP versions, support flags, system callbacks, and per-subsystem configs.
- `ras_core_context` aggregates all rascore submodules plus state like seqno FIFOs, `ras_core_enabled`, firmware features.
- Declares nearly all rascore entrypoints and helpers.

Dependencies:
- Pulls in every major rascore sub-header plus `ras_sys.h`.

Integration role:
- This is the internal ABI between rascore modules and between rascore and the AMDGPU manager layer.

Risks:
- Very broad include surface; changes propagate widely.
- `ras_core_context` is large and stateful, so initialization ordering matters.

Study notes:
- The design is modular via callback tables, but the central context remains monolithic.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_aca.c`
Purpose: generic ACA (Accelerator Check Architecture) error collection, parsing dispatch, ECC accounting, bad-bank logging, and block-level aggregation.

Important symbols/configuration:
- `aca_banks_update()` is the main flow: query bank count, dump banks, identify matching block, parse ECC info, assign seqnos, log ring entries, and update counters/persistent bad-page records.
- `aca_log_bad_bank()` updates per-socket/die/xcd counters under lock and pushes UMC deferred errors into EEPROM/UMC logging paths.
- `aca_get_bank_seqno()` maps parsed error type to rascore sequence FIFOs.
- `ras_aca_get_block_ecc_count()`, `ras_aca_clear_*()` provide aggregate query/reset behavior.
- `ras_aca_sw_init/hw_init` size and bind block tables based on config/IP function descriptors.

Dependencies:
- Uses MP1 dump/query helpers, log ring, UMC/EEPROM helpers, `ras_aca_v1_0` block descriptors, and many rascore APIs.

Integration role:
- Core analytics layer turning raw firmware MCA/ACA bank dumps into per-block ECC state and logs.

Risks:
- Matching/parsing is table-driven; wrong block identification would misclassify hardware errors.
- Sequence-number behavior around fatal replay (`ue_updated_mark`) is subtle.
- UMC deferred-error persistence differs depending on firmware EEPROM support.

Study notes:
- GFX is handled specially with per-XCD accounting; other blocks aggregate at die level.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_aca.h`
Purpose: ACA type definitions and public APIs.

Important symbols/configuration:
- Defines maximum topology sizes, error masks, ACA register indices, raw/parsed bank structures, ECC count hierarchies (`socket -> aid -> xcd`), block descriptors, and `struct ras_aca`.
- `struct aca_bank_hw_ops` provides the parser/matcher plugin interface.
- Declares init/fini/update/query/reset helpers and fatal-mark helpers.

Dependencies:
- Includes `ras.h`.

Integration role:
- Shared contract for ACA generic logic and ACA IP-version-specific match/parse implementations.

Risks:
- Max constants here must stay aligned with higher-level topology config.
- `aca_blk[MAX_ACA_RAS_BLOCK]` reserves more slots than currently defined blocks; consumers must respect `blk_info` presence.

Study notes:
- The separation between `aca_block_info` and `aca_block` mirrors hardware descriptor vs runtime state.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_aca_v1_0.c`
Purpose: ACA IP v1.0 hardware-specific bank matching and ECC parsing rules.

Important symbols/configuration:
- `aca_hwid_mcatypes[]` maps abstract ACA HWIP types to MCA `hwid/mcatype`.
- Matchers distinguish default, GFX, SDMA, MMHUB, and XGMI banks using `IPID` instance IDs and `SYND` error codes.
- Parsers implement domain-specific ECC semantics:
  - `aca_parse_umc_bank()` distinguishes CE/UE/DE using status bits and error-code extension.
  - `aca_parse_bank_default()` treats poison/deferred as DE, otherwise uses queried bank type.
  - `aca_parse_xgmi_bank()` filters counts by extended error code.
- Exports `ras_aca_func_v1_0` with five supported block descriptors.

Dependencies:
- Uses decode macros from `ras_aca_v1_0.h` and status helpers from rascore.

Integration role:
- Supplies `ras_aca.c` with the concrete rules for interpreting raw ACA bank registers on this ACA IP.

Risks:
- The code comments admit several magic values come from SMU headers; mismatches with firmware definitions would break classification.
- Some error-count rules depend on nuanced status/ext-error combinations.

Study notes:
- This file is the actual hardware taxonomy for ACA logs in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_aca_v1_0.h`
Purpose: register-field decode macros and symbolic constants for ACA v1.0 parsing.

Important symbols/configuration:
- Bitfield extractors for ACA STATUS, IPID, MISC0, and SYND registers.
- Constants for notable extended error codes and specific SMN instance IDs used by bank matchers.
- Exports `ras_aca_func_v1_0`.

Dependencies:
- Includes `ras.h` and uses `GENMASK_ULL`.

Integration role:
- Hardware decode layer consumed by `ras_aca_v1_0.c`.

Risks:
- These macros are ABI-critical; wrong bit positions would silently poison all ACA interpretation.

Study notes:
- The file makes the parser readable by naming MCA/IPID fields explicitly.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_cmd.c`
Purpose: generic rascore command dispatcher and implementation for common user/manager-visible RAS commands.

Important symbols/configuration:
- Defines interface version `6.0`.
- `rascore_handle_cmd()` dispatches a fixed command map.
- Implemented commands include ECC status, bad-page listing/clearing, error-count reset, CPER snapshot/record export, batch trace snapshot/records, and PSP-triggered error injection.
- `ras_cmd_get_group_bad_pages()` pages bad-page records into fixed-size groups.
- Translation helpers `ras_cmd_translate_soc_pa_to_bank()` and `ras_cmd_translate_bank_to_soc_pa()` adapt UMC address translators.
- `ras_cmd_init()` establishes a device handle via XOR with `RAS_CMD_DEV_HANDLE_MAGIC`.

Dependencies:
- Uses ACA query/reset, UMC bad-page APIs, EEPROM reset APIs, CPER generation, log ring, PSP injection, and user-copy helpers.

Integration role:
- The reusable command engine beneath manager and VF wrappers.

Risks:
- `RAS_CMD_MAX_IN_SIZE` is small and fixed; callers must conform strictly.
- Device-handle generation is simple obfuscation, not authentication.
- Some commands copy variable amounts to userspace and degrade all failures to generic command errors.

Study notes:
- Manager code adds validation and transport, but most command semantics are defined here.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_cmd.h`
Purpose: common RAS command ABI definition.

Important symbols/configuration:
- Command ID ranges separate common, AMDGPU, MXGPU, and VF namespaces.
- `enum ras_cmd_id` defines the current common interface.
- `struct ras_cmd_ctx` is the packed wire/execution container with fixed input area and flexible output area.
- Numerous request/response structs define ABI for ECC queries, injection, bad pages, address translation, CPER export, batch traces, auto-update, address validity, retired-address conversion, and all-block ECC status.
- Constants like `RAS_CMD_MAX_IN_SIZE`, `RAS_CMD_MAX_BATCH_NUM`, `RAS_CMD_MAX_TRACE_NUM`, `MAX_RAS_BLOCK_NUM` constrain protocol payloads.

Dependencies:
- Includes `ras.h`, `ras_eeprom.h`, `ras_log_ring.h`, `ras_cper.h`.

Integration role:
- This is the command protocol contract shared across rascore, manager, VF transport, and likely userspace interfaces.

Risks:
- ABI is heavily size-sensitive due to packed structs and embedded fixed arrays.
- `ras_cmd_ctx` flexible-array layout means buffer sizing must be exact; many callers allocate page-sized envelopes.

Study notes:
- The interface supports both synchronous command/response and remote auto-updated shared-memory modes.
