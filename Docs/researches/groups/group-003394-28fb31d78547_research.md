## `sources/bpf-next/drivers/tty/vt/vt_ioctl.c`
- Purpose: central VT/KD ioctl implementation for Linux virtual consoles, covering keyboard/display ioctls, VT lifecycle, process-controlled VT switching, wait/event APIs, resize/deallocate paths, compat handling, and suspend-driven console moves.
- Important symbols: `vt_ioctl()` is the top-level dispatcher; `vt_k_ioctl()` handles KD/KDSETMODE/keyboard/font/sound ioctls; `vt_io_ioctl()` handles screen map/unimap/color map ioctls; `change_console()` and `complete_change_console()` implement front/back halves of VT switching; `vt_event_post()` / `vt_event_wait_ioctl()` implement `VT_WAITEVENT`; `vt_compat_ioctl()` adapts 32-bit userspace layouts.
- Dependencies: tightly coupled to `struct vc_data`, `vc_cons[]`, `fg_console`, tty ownership/capability checks, `console_lock`, keyboard helpers (`vt_do_*`), selection state, waitqueues/spinlocks for event delivery, and PM helpers for suspend console migration.
- Integration role: this is the VT user ABI boundary. It translates user-visible console numbering (1..N, with 0 meaning current in some paths) to kernel indices (0..N-1), mediates permission checks, and coordinates with console switching, tty lifetime, and process-controlled VTs.
- Risks: many user-copy paths and ABI-specific semantics; mixed locking styles (`guard`, `scoped_guard`, raw `console_lock()`); several FIXME comments around tty/refcount/locking; resize/deallocate loops touch global console state; compat pointer reinterpretation in `compat_kdfontop_ioctl()` / `compat_unimap_ioctl()` is easy to break; switch behavior depends on process liveness and graphics/text mode interactions.

## `sources/bpf-next/drivers/ufs/Kconfig`
- Purpose: top-level UFS driver menu entry.
- Important symbols/config: `menuconfig SCSI_UFSHCD` is the main tristate; depends on `SCSI && SCSI_DMA`; selects `PM_DEVFREQ`, `DEVFREQ_GOV_SIMPLE_ONDEMAND`, and `NLS`.
- Dependencies: conditionally pulls in `drivers/ufs/core/Kconfig` and `drivers/ufs/host/Kconfig` only when `SCSI_UFSHCD` is enabled.
- Integration role: establishes the build-time root for the whole UFS subsystem and forces devfreq/NLS support expected by the core.
- Risks/study notes: help text explicitly warns against modularizing if rootfs is on UFS; `depends on RPMB || !RPMB` is effectively always true and exists only to keep RPMB symbols visible to Kconfig dependency logic.

## `sources/bpf-next/drivers/ufs/Makefile`
- Purpose: top-level build orchestration for UFS.
- Important symbols/config: `obj-$(CONFIG_SCSI_UFSHCD) += core/ host/`.
- Dependencies: only builds when `CONFIG_SCSI_UFSHCD` is enabled.
- Integration role: enforces link order where `core/` is linked before vendor `host/` drivers.
- Risks/study notes: the comment indicates ordering matters for initialization, so moving objects between directories can create subtle probe/init regressions.

## `sources/bpf-next/drivers/ufs/core/Kconfig`
- Purpose: feature toggles for optional UFS core subsystems.
- Important symbols/config: `SCSI_UFS_BSG`, `SCSI_UFS_CRYPTO`, `SCSI_UFS_FAULT_INJECTION`, `SCSI_UFS_HWMON`.
- Dependencies: BSG selects `BLK_DEV_BSGLIB`; crypto depends on `BLK_INLINE_ENCRYPTION`; fault injection depends on `FAULT_INJECTION`; hwmon depends on `SCSI_UFSHCD=HWMON || HWMON=y`.
- Integration role: gates compilation of optional control/debug/monitoring modules that appear throughout `drivers/ufs/core`.
- Risks/study notes: these symbols materially change runtime interfaces (`bsg`, hwmon nodes, fault injection, inline crypto), so ABI/debug surface depends heavily on config.

## `sources/bpf-next/drivers/ufs/core/Makefile`
- Purpose: object composition for the UFS core library object.
- Important symbols/config: `ufshcd-core.o` aggregates `ufshcd.o`, `ufs-sysfs.o`, `ufs-mcq.o`, `ufs-txeq.o`, plus optional feature objects keyed off config symbols.
- Dependencies: `CONFIG_RPMB`, `CONFIG_DEBUG_FS`, `CONFIG_SCSI_UFS_BSG`, `CONFIG_SCSI_UFS_CRYPTO`, `CONFIG_SCSI_UFS_FAULT_INJECTION`, `CONFIG_SCSI_UFS_HWMON`.
- Integration role: shows which source files are built into the main core object versus optional add-ons.
- Risks/study notes: feature files are not standalone modules here; they are linked into `ufshcd-core.o`, so initialization/teardown is owned by core code elsewhere.

## `sources/bpf-next/drivers/ufs/core/ufs-debugfs.c`
- Purpose: creates per-HBA debugfs controls and reports for UFS stats, exception-event masking, saved error injection, and TX equalization introspection/retraining.
- Important symbols: global root `ufs_debugfs_root`; `ufs_debugfs_hba_init()/exit()`; `ufs_debugfs_exception_event()` rate-limits EE handling; `ufs_saved_err_write()` mutates `hba->saved_err` / `saved_uic_err` and schedules EH; TXEQ handlers expose `host_tx_eq_params`, `device_tx_eq_params`, EQTR records, and `tx_eq_ctrl`.
- Dependencies: debugfs, `seq_file`, workqueues, runtime PM via `ufshcd_rpm_get_sync()`, `host_sem`, `ee_ctrl_mutex`, TXEQ helpers from `ufshcd-priv.h`, and HBA fields like `ufs_stats`, `tx_eq_params`, capability bits, and exception-event masks.
- Integration role: debug/operator surface layered on top of core state. It both observes (`stats`, FOM matrices) and perturbs runtime (`saved_err`, `exception_event_mask`, `tx_eq_ctrl retrain`).
- Risks: some handlers discriminate behavior by debugfs file name string comparisons; write paths can trigger error handling or hardware retraining; access serialization relies on helper pair `ufs_debugfs_get_user_access()` / `put_user_access()` and correct `host_sem` usage; gear value is smuggled via `i_private` casts.

## `sources/bpf-next/drivers/ufs/core/ufs-debugfs.h`
- Purpose: public debugfs hook declarations for the UFS core.
- Important symbols/config: real prototypes under `CONFIG_DEBUG_FS`, stubbed no-op inlines otherwise.
- Dependencies: only forward-declares `struct ufs_hba`; includes `linux/init.h` and `linux/types.h`.
- Integration role: lets core code call debugfs setup/teardown unconditionally while compiling away feature cost when debugfs is disabled.
- Risks/study notes: no-op stubs mean callers must not rely on side effects when `CONFIG_DEBUG_FS=n`.

## `sources/bpf-next/drivers/ufs/core/ufs-fault-injection.c`
- Purpose: exposes fault-injection controls for UFS error-handler triggering and completion timeout simulation.
- Important symbols: module params `trigger_eh` and `timeout`; per-feature `DECLARE_FAULT_ATTR`; `ufs_fault_inject_hba_init()` copies global fault attributes into each HBA and optionally creates debugfs nodes; `ufs_trigger_eh()` / `ufs_fail_completion()` consult `should_fail()`.
- Dependencies: generic kernel fault-injection framework, module-param callbacks, optional `CONFIG_FAULT_INJECTION_DEBUG_FS`, and `hba->debugfs_root`.
- Integration role: bridges global kernel fault-injection configuration into per-HBA state so runtime I/O paths can ask whether to fail.
- Risks: attributes are seeded from global statics, so different HBAs share initial policy; malformed parameter strings are rejected by `setup_fault_attr()`; debugfs nodes only exist with extra config.

## `sources/bpf-next/drivers/ufs/core/ufs-fault-injection.h`
- Purpose: header for optional UFS fault-injection hooks.
- Important symbols/config: declarations under `CONFIG_SCSI_UFS_FAULT_INJECTION`, otherwise stub inlines returning safe defaults.
- Integration role: allows core/error paths to call fault injection unconditionally.
- Risks/study notes: disabled-config behavior is fully compiled out, so tests relying on injection need the config enabled.

## `sources/bpf-next/drivers/ufs/core/ufs-hwmon.c`
- Purpose: exposes UFS temperature-related exception events and attributes through the hwmon subsystem.
- Important symbols: `ufs_hwmon_probe()/remove()/notify_event()`; `ufs_hwmon_read()` reads enable/crit/lcrit/input; `ufs_hwmon_write()` toggles urgent-temp exception bits; `ufs_get_temp()` converts UFS attribute encoding to milli-Celsius via `(value - 80) * 1000`.
- Dependencies: hwmon core, UFS query-attribute interface, `host_sem`, runtime PM, and exception-event mask helpers.
- Integration role: converts UFS-native attributes and EE notifications into standard hwmon files and alarm notifications.
- Risks: access is refused while shutdown/user access is blocked; write path only supports enable 0/1; temperature `0` is treated as no data; code currently ignores `type`/`channel` beyond expected single-temp shape.

## `sources/bpf-next/drivers/ufs/core/ufs-mcq.c`
- Purpose: core implementation for UFS multi-circular-queue operation: queue sizing, memory allocation, register programming, CQ polling/completion, and abort/cleanup support.
- Important symbols: module params `rw_queues`, `read_queues`, `poll_queues`; `ufshcd_mcq_init()` sizes queues and allocates `hba->uhq`; `ufshcd_mcq_make_queues_operational()` programs SQ/CQ register sets; `ufshcd_mcq_poll_cqe_lock()` and `ufshcd_mcq_compl_all_cqes_lock()` drain completions; `ufshcd_mcq_abort()` handles MCQ abort semantics.
- Dependencies: HCI register layout/macros, DMA-coherent memory, block-mq hardware queues, SCSI command/tag mapping, variant ops for resource/runtime config, and quirk bits such as `UFSHCD_QUIRK_MCQ_BROKEN_RTC` / `_BROKEN_INTR`.
- Integration role: this is the main data-path backend when MCQ mode is enabled, bridging blk-mq queue topology to UFS host-controller queue registers and CQE processing.
- Risks: queue-count policy is runtime-tunable via module params and must fit hardware capabilities; some cleanup paths intentionally operate with the controller disabled; abort logic depends on SQ stop/start and can fall back poorly on broken RTC hardware; CQ tag derivation differs between UFSHCI 4.0 and 4.1+.

## `sources/bpf-next/drivers/ufs/core/ufs-rpmb.c`
- Purpose: registers OP-TEE-style RPMB devices for UFS RPMB regions and routes RPMB frames over UFS security protocol commands.
- Important symbols: `ufs_sec_submit()` builds `SECURITY_PROTOCOL_IN/OUT` CDBs; `ufs_rpmb_route_frames()` validates RPMB frame layouts by request type and issues write/result-read/read sequences; `ufs_rpmb_probe()` creates one `ufs_rpmb_dev` per nonzero region; `ufs_rpmb_remove()` unregisters them.
- Dependencies: SCSI execute path, `linux/rpmb.h`, UFS device info (`device_id`, `rpmb_region_size[]`, `rpmb_io_size`, `b_advanced_rpmb_en`), device model registration, and a private `ufs_rpmb_bus_type`.
- Integration role: exposes each RPMB region as an `rpmb_dev` backed by the UFS WLUN, but skips registration when advanced RPMB is present.
- Risks: region/device lifetime is split across `device_register()` and `rpmb_dev_register()`; `ufs_rpmb_device_release()` only unregisters the `rpmb_dev`; command sequencing differs by RPMB op and wrong frame sizing is rejected aggressively; code depends on `device_id` availability for unique IDs.

## `sources/bpf-next/drivers/ufs/core/ufs-sysfs.c`
- Purpose: very broad sysfs surface for UFS controller/device state, power policy, descriptors, flags, attributes, write booster controls, monitoring counters, HID defrag controls, and per-LUN descriptor access.
- Important symbols: `ufs_sysfs_add_nodes()/remove_nodes()` create/remove grouped attributes; `ufshcd_us_to_ahit()` exports auto-hibern8 encoding; helper macros `UFS_DESC_PARAM`, `UFS_STRING_DESCRIPTOR`, `UFS_FLAG`, `UFS_ATTRIBUTE`, `UFS_UNIT_DESC_PARAM` generate many readonly descriptor/flag/attribute files; `ufs_sysfs_groups[]` is the top-level group registry.
- Dependencies: heavy use of `host_sem`, runtime PM, `ufshcd_query_*` / `ufshcd_read_desc_param()`, HCI register reads, device info fields, block queue freeze for `max_number_of_rtt_store()`, and standard sysfs/device attribute APIs.
- Integration role: primary admin/inspection ABI for the UFS core. It exposes both controller-local settings (`rpm_lvl`, `auto_hibern8`, PM QoS) and device-query backed properties (descriptors, flags, attributes, HID).
- Risks: large ABI surface with many mutable knobs; most handlers assume `hba->ufs_device_wlun`-backed PM and access gating; several writes have side effects on live hardware (`wb_on`, `auto_hibern8`, HID triggers, `max_number_of_rtt`); descriptor access paths cap param reads to 8 bytes; some stores silently ignore changes in certain states, e.g. monitor chunk size only when disabled.

## `sources/bpf-next/drivers/ufs/core/ufs-sysfs.h`
- Purpose: sysfs entrypoint declarations for the UFS core and exported per-LUN attribute groups.
- Important symbols: `ufs_sysfs_add_nodes()`, `ufs_sysfs_remove_nodes()`, `ufs_sysfs_unit_descriptor_group`, `ufs_sysfs_lun_attributes_group`.
- Integration role: separates generic device-node setup from per-LUN group export.
- Risks/study notes: consumers need to attach the exported attribute groups to the right device type; header carries no config guards.

## `sources/bpf-next/drivers/ufs/core/ufs-txeq.c`
- Purpose: adaptive TX equalization training/retraining for high-speed UFS gears, including preset filtering, FOM evaluation, adapt-length calculation, parameter caching, and application to host/device lanes.
- Important symbols: module params `use_adaptive_txeq`, `adaptive_txeq_gear`, `use_txeq_presets`, `txeq_presets_selected[]`; `ufshcd_config_tx_eq_settings()` is the public entrypoint; `ufshcd_tx_eqtr()` / `__ufshcd_tx_eqtr()` run the training loop; `ufshcd_apply_tx_eq_settings()` writes chosen settings; `ufshcd_retrain_tx_eq()` performs explicit retraining.
- Dependencies: UIC/DME get/set APIs, variant ops hooks (`get_rx_fom`, `apply_tx_eqtr_settings`, `tx_eqtr_notify`, `negotiate_pwr_mode`), HBA cached power info, TXEQ capability fields, and debugfs consumers that read `hba->tx_eq_params`.
- Integration role: implements the algorithmic side of TXEQ for UFSHCI v5-era hardware. It is invoked before/around power-mode changes and can be retriggered by debugfs.
- Risks: feature is opt-in via module params; only HS-G4+ is trained, with more complex PAM-4 handling for HS-G6; correctness depends on many cached per-gear structures and vendor ops; failures during prepare/notify/training can leave power mode temporarily changed until unprepare restores old state.

## `sources/bpf-next/drivers/ufs/core/ufs_bsg.c`
- Purpose: exposes a bsg queue for raw UPIU, UIC, and advanced RPMB commands to userspace.
- Important symbols: `ufs_bsg_request()` dispatches by `msgcode`; `ufs_bsg_alloc_desc_buffer()` handles descriptor payload allocation/copying; `ufs_bsg_exec_advanced_rpmb_req()` validates EHS metadata, maps SG lists, and calls `ufshcd_advanced_rpmb_req_handler()`; `ufs_bsg_probe()/remove()` manage the bsg device node and queue.
- Dependencies: bsg-lib, DMA mapping, SCSI host/device model, raw UPIU/UIC helpers from `ufshcd-priv.h`, and UFS version/device capability checks for advanced RPMB.
- Integration role: low-level escape hatch for management/testing tools that need direct UFS protocol access outside normal block I/O.
- Risks: only successful jobs call `bsg_job_done()` here; callers must handle error completion semantics correctly; descriptor lengths and payload sizes are validated but still user-driven; advanced RPMB path depends on precise request typing and DMA direction selection.

## `sources/bpf-next/drivers/ufs/core/ufs_bsg.h`
- Purpose: optional BSG interface declarations.
- Important symbols/config: `ufs_bsg_probe()` / `ufs_bsg_remove()` are real under `CONFIG_SCSI_UFS_BSG`, stubbed otherwise.
- Integration role: lets the main core include BSG setup without local `#ifdef`s.
- Risks/study notes: disabled-config stub returns success, so probe code may appear to succeed without creating any userspace endpoint.

## `sources/bpf-next/drivers/ufs/core/ufs_trace.h`
- Purpose: tracepoint definitions for UFS controller lifecycle, power management, command flow, UIC commands, UPIUs, and exception events.
- Important symbols: exported enums via `TRACE_DEFINE_ENUM`; trace events such as `ufshcd_clk_gating`, `ufshcd_clk_scaling`, `ufshcd_command`, `ufshcd_uic_command`, `ufshcd_upiu`, `ufshcd_exception_event`; reusable classes `ufshcd_profiling_template` and `ufshcd_template`.
- Dependencies: tracepoint infrastructure, `ufs_trace_types.h`, UFS enum/macros, and controller/device fields used in printk formatting.
- Integration role: stable instrumentation surface for runtime diagnosis and userspace tracing tools; `TRACE_INCLUDE_PATH` points back into `drivers/ufs/core`.
- Risks: trace payload formats are effectively ABI for tooling; enum/string tables must stay synchronized with underlying constants; command trace assumes specific header/TSF byte sizes.

## `sources/bpf-next/drivers/ufs/core/ufs_trace_types.h`
- Purpose: shared enum definitions used by UFS tracepoints.
- Important symbols: `enum ufs_trace_str_t` and `enum ufs_trace_tsf_t`.
- Integration role: keeps tracepoint argument typing centralized and avoids duplicating enums in `ufs_trace.h`.
- Risks/study notes: small file, but changing enum order/value affects trace decoding because `ufs_trace.h` exports them to tracing userspace.

## `sources/bpf-next/drivers/ufs/core/ufshcd-crypto.c`
- Purpose: integrates UFS hardware inline encryption with the block-layer crypto profile/keyslot model.
- Important symbols: `ufs_crypto_algs[]` maps block crypto modes to UFS algorithm/key-size pairs; `ufshcd_program_key()` writes config entries to hardware registers; `ufshcd_crypto_keyslot_program()/evict()` implement `blk_crypto_ll_ops`; `ufshcd_hba_init_crypto_capabilities()` discovers and advertises hardware crypto support; `ufshcd_crypto_enable()` decides whether `CRYPTO_GENERAL_ENABLE` should be used after reset.
- Dependencies: `blk-crypto`, UFS crypto capability/config register layout, runtime HBA hold/release around MMIO writes, vendor quirk bits, and optional vendor-managed custom crypto profiles.
- Integration role: translates Linux block encryption requests into UFS keyslot programming and advertises supported modes/data-unit sizes upstream.
- Risks: programming order matters (`CFGE` cleared first, dword 16 written last); only AES-256-XTS is mapped in visible code; reset may wipe keyslots so reprogramming is required; init failure clears `UFSHCD_CAP_CRYPTO`, silently downgrading feature availability.

## `sources/bpf-next/drivers/ufs/core/ufshcd-crypto.h`
- Purpose: crypto helper inlines used in request preparation and PRDT handling.
- Important symbols: `ufshcd_prepare_lrbp_crypto()`, `ufshcd_prepare_req_desc_hdr_crypto()`, `ufshcd_crypto_fill_prdt()`, `ufshcd_crypto_clear_prdt()`, plus public init/register declarations.
- Dependencies: block request crypto context, `struct ufshcd_lrb`, request descriptor header fields, and vendor op `fill_crypto_prdt`.
- Integration role: per-request glue between blk-crypto metadata and the UFS request/descriptor format.
- Risks: `ufshcd_crypto_clear_prdt()` zeroizes PRDT only for `UFSHCD_QUIRK_KEYS_IN_PRDT`; disabled-config stubs remove all behavior, so request paths must tolerate absent crypto support cleanly.

## `sources/bpf-next/drivers/ufs/core/ufshcd-priv.h`
- Purpose: private core header aggregating internal helpers, feature hooks, wrapper vops, PM helpers, queue primitives, and optional subsystem declarations for the UFS core.
- Important symbols: `ufshcd_is_user_access_allowed()`, `ufshcd_wb_get_query_index()`, many `ufshcd_vops_*` wrappers, runtime PM helpers (`ufshcd_rpm_get_sync()` etc.), MCQ queue helpers (`ufshcd_inc_sq_tail()`, `ufshcd_mcq_cur_cqe()`), `ufs_is_valid_unit_desc_lun()`, and optional RPMB/hwmon declarations.
- Dependencies: `struct ufs_hba` layout from `<ufs/ufshcd.h>`, PM runtime, variant-op callbacks, and many core types referenced by other files in this manifest.
- Integration role: the internal contract tying together `ufs-sysfs`, `ufs-debugfs`, `ufs-mcq`, `ufs-txeq`, crypto, hwmon, BSG, and RPMB. Most cross-file coupling in this subset is visible through this header.
- Risks: many wrappers return `-ENOTSUPP` or no-op defaults, so callers must distinguish optional from required behavior; helper inlines assume `hba->ufs_device_wlun` exists for PM paths; queue/tag helpers are hot-path and encode layout assumptions such as CQE/SQE sizing and shared tag-set usage.
