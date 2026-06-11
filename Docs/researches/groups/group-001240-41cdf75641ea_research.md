## `sources/bpf-next/drivers/crypto/intel/qat/qat_420xx/adf_drv.c`
PCI PF driver entrypoint for QAT 420xx. `adf_probe()` allocates `adf_accel_dev`/`adf_hw_device_data`, reads revision and `ADF_GEN4_FUSECTL4_OFFSET`, derives AE/accelerator masks, initializes config via `adf_gen4_cfg_dev_init()`, maps BARs selected by `ADF_GEN4_BAR_MASK`, enables DMA, then calls `adf_dev_up()` and `adf_sysfs_init()`. Cleanup is centralized in `adf_cleanup_accel()` and used from probe failure, remove, and shutdown. Dependencies are the common device manager/config/debugfs/gen4 helpers plus the 420xx-specific `adf_init_hw_data_420xx()`/`adf_clean_hw_data_420xx()`. Risk points: probe rejects devices if AE bit 0 is absent (`~ae_mask & 0x01`), assumes gen4 BAR layout, and `adf_shutdown()` does not null-check the lookup result.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_4xxx/Makefile`
Build glue for the 4xxx PF module. `CONFIG_CRYPTO_DEV_QAT_4XXX` produces `qat_4xxx.o` from `adf_drv.o` and `adf_4xxx_hw_data.o`. Integration role is narrow but ABI-relevant: object composition determines which hardware description and PCI probe logic ship together.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_4xxx/adf_4xxx_hw_data.c`
4xxx hardware description/population file. It defines firmware object tables (`adf_4xxx_fw_objs`, `adf_402xx_fw_objs`), service-to-firmware layouts (`adf_fw_*_config`), fuse-based AE masking in `get_ae_mask()`, capability synthesis in `get_accel_cap()`, thread enable masks, RL initialization, and `adf_init_hw_data_4xxx()` which fills most function pointers in `struct adf_hw_device_data`. It depends heavily on gen4 shared helpers (`adf_gen4_*`) and on config-service parsing via `adf_get_service_enabled()`. Main integration role is adapting the common QAT core to 401xx/402xx/4xxx SKUs with different firmware names and asym thread masks. Risks/study notes: service mode directly changes capability exposure and firmware object selection; DCC intentionally removes public symmetric capability while retaining chaining support; object count consistency is guarded with `static_assert`.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_4xxx/adf_4xxx_hw_data.h`
4xxx hardware constants header. Defines engine counts/masks, parity/RAS masks, firmware filenames for 4xxx and 402xx SKUs, rate-limiting constants, and nominal AE frequency. Consumers are `adf_4xxx_hw_data.c` and module metadata in the driver. Study note: this file is the authoritative source for firmware blob names exposed via `MODULE_FIRMWARE()`.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_4xxx/adf_drv.c`
PCI PF driver for 4xxx/401xx/402xx devices. Flow mirrors 420xx: allocate device state, register with devmgr, call `adf_init_hw_data_4xxx(ent->device)`, read fuse/revision data, build config, enable PCI/DMA, run gen4 config init, map BARs, save PCI state, then start via `adf_dev_up()` and `adf_sysfs_init()`. Dependencies are generic QAT PF infrastructure plus 4xxx-specific hw-data setup. Risk/study note: this older-style driver manually unwinds failures instead of using devm actions, so cleanup ordering matters.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_6xxx/Makefile`
Build glue for gen6 PF support. `qat_6xxx.o` is composed from `adf_drv.o` and `adf_6xxx_hw_data.o` under `CONFIG_CRYPTO_DEV_QAT_6XXX`. This isolates new-gen PCI logic from older PF modules.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_6xxx/adf_6xxx_hw_data.c`
Gen6 hardware adaptation layer and the densest per-device file in this subset. It defines service-aware ring/thread allocation (`struct adf_ring_config`, `get_rp_config()`, `adf_gen6_get_arb_mask()`, `get_ring_to_svc_map()`), compression/decompression request template builders for gen6 firmware (`build_comp_block()`, `build_decomp_block()`), device bring-up helpers (`adf_init_device()`, VC programming, PM enable), fuse/capability logic including WCY SKU behavior, anti-rollback enablement, RL slice accounting, and full `adf_init_hw_data_6xxx()`. Dependencies include admin messaging, bank state save/restore, config-service parsing, gen6 PM/RAS/TL/shared helpers, compression firmware structs, and CSR definitions from the paired header. Integration role: it maps abstract services and common lifecycle hooks onto gen6-specific arbitration, BAR layout, firmware, PM, and virtualization-safe reset handling. Risks/study notes: WCY detection is fuse-derived and drastically narrows supported services; `get_rp_config()` encodes policy for 1/2/3 concurrent services and is central to queue behavior; DCC rewrites capabilities rather than OR-ing them; VC setup after FLR is mandatory for traffic-class correctness.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_6xxx/adf_6xxx_hw_data.h`
Gen6 constants and inline helpers. It defines BAR indexes, fuse offsets, MSI-X/arbiter/admin CSR offsets, watchdog/ring-reset/VC control registers, RL parameters, firmware names, capability-fuse bits, and `adf_6xxx_is_wcy()`. This header is the register/ABI map for `adf_6xxx_hw_data.c` and the gen6 probe path. Risk note: WCY classification is inverted from `ICP_ACCEL_GEN6_MASK_WCP_WAT_SLICE`, so readers should verify semantics before reusing it elsewhere.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_6xxx/adf_drv.c`
Modernized gen6 PF probe driver using devm teardown actions. `adf_probe()` reads all relevant fuses up front, enables PCI before devmgr registration cleanup hooks are installed, initializes gen6 hw data, creates config (`adf_gen6_cfg_dev_init()` chooses `sym`, `dc`, or `sym;asym` based on SKU/id), maps fixed BAR numbers via `pcim_iomap_region()`, saves PCI state for FLR recovery, then brings the device up. Dependencies include gen6 shared constants, heartbeat config preservation, common config/debugfs/devmgr, and hw-data callbacks. Compared with older PF drivers, integration is tighter with devm lifetime management and fixed BAR-to-slot remapping (`bar_map[]`). Risks: no `.remove` callback means teardown relies on managed actions and PCI core behavior; the AE validity check uses `ADF_GEN6_ACCELERATORS_MASK`, which is slightly non-obvious because it tests admin AE presence indirectly.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxx/Makefile`
Build file for c3xxx PF support. Links `adf_drv.o` and `adf_c3xxx_hw_data.o` into `qat_c3xxx.o` when enabled. This reflects the older gen2-style split between PCI probe and hw description.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxx/adf_c3xxx_hw_data.c`
c3xxx/gen2 hardware data population. Key logic is fuse/strap-based accelerator and AE masking, timestamp clock derivation (`get_ts_clock()`), measured clock support via `adf_dev_measure_clock()`, fixed arbiter map `thrd_to_arb_map`, SR-IOV thread configuration, and `adf_init_hw_data_c3xxx()` assigning gen2 callbacks. Dependencies are gen2 config/hw-data/pfvf helpers plus heartbeat support. Integration role is to bind older c3xxx silicon to the common core with measured clocks and gen2 admin/arbiter behavior. Risk note: AE masks are derived from both hardware fuses and software straps, so misread straps can silently change visible engine topology.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxx/adf_c3xxx_hw_data.h`
c3xxx constants header. Defines BAR assignments, engine/accelerator counts and masks, softstrap CSR offset, AE-to-function map register counts, allowed clock range, and firmware filenames. It is consumed by both c3xxx probe and hw-data files. Study note: `ADF_C3XXX_SRAM_BAR` and `ADF_C3XXX_PMISC_BAR` both map to BAR 0, which matches older device layouts and is easy to misread.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxx/adf_drv.c`
Older non-devm PF probe/remove implementation for c3xxx. It does explicit NUMA-aware `kzalloc_node()`, devmgr registration, fuse/strap reads, config creation, `pci_enable_device()`, 48-bit DMA selection, manual BAR discovery/mapping via `pci_iomap()`, state save, debugfs init, and `adf_dev_up()`. Cleanup is split between `adf_cleanup_accel()` and `adf_cleanup_pci_dev()`, with explicit `kfree()` on device structs. Dependencies are the older gen2 hw-data path and generic QAT services. Risks: many manual error paths, BAR loop stops on zero `base_addr`, and remove order matters because devmgr entries and PCI mappings are manually owned.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxxvf/Makefile`
Build file for c3xxx VF support. Produces `qat_c3xxxvf.o` from VF probe and VF hw-data files. Integration significance is that VFs are packaged separately from PF support.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxxvf/adf_c3xxxvf_hw_data.c`
VF-oriented hardware data initializer for c3xxx. It exposes fixed single-accelerator/single-AE topology, VF ISR alloc/free hooks, VF-to-PF admin notifications (`adf_vf2pf_notify_init`, shutdown), no-op admin/arbiter/error-correction functions, and gen2 VF PFVF/csr/dc ops. Dependencies are gen2 virtual-function helpers and PFVF messaging. Integration role: makes the common lifecycle work for a VF that delegates most privileged actions to its PF. Risk/study note: instance indexing is updated via `adf_devmgr_update_class_index()`, so VF attach/detach affects user-visible instance numbering.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxxvf/adf_c3xxxvf_hw_data.h`
Minimal VF constant header. It defines fixed BARs, masks, one-bank/one-engine topology, and exposes init/cleanup prototypes. Consumers are the VF probe code and any shared gen2 VF logic. Study note: TX mask `0xFF` paired with only one bank reflects ring-level, not bank-count, semantics.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxxvf/adf_drv.c`
Older VF PCI driver. It allocates a VF `adf_accel_dev`, links it to the PF via `pdev->physfn` in devmgr, initializes fixed VF hw data, creates config, enables PCI and 48-bit DMA, maps BARs manually, initializes VF2PF completion state, starts debugfs, then calls `adf_dev_up(accel_dev, false)`. Dependencies include VF workqueue cleanup (`adf_flush_vf_wq`) and PF association from the device manager. Risks: assumes PF is already present; no explicit shutdown handler; lifetime is fully manual.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62x/Makefile`
Build file for c62x PF support. Links `adf_drv.o` and `adf_c62x_hw_data.o`. Same role as other per-family makefiles: select hardware-specific object composition.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62x/adf_c62x_hw_data.c`
c62x/gen2 hardware data population. Similar to c3xxx but scaled to 5 accelerators/10 AEs and a different SKU classifier (`8 -> SKU2`, `10 -> SKU4`). It reuses measured clock logic, fixed arbiter mappings, gen2 PFVF hooks, and standard gen2 device configuration. Dependencies are the same gen2 common layers plus heartbeat. Risk/study note: most behavior is inherited, so divergences are primarily topology/masks/SKU rules rather than algorithms.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62x/adf_c62x_hw_data.h`
c62x constants header. Defines BAR layout, masks, softstrap offset, AE2FUNC register counts, frequency bounds, and firmware file names. Used by c62x probe/hw-data code. Study note: `ADF_C62X_MAX_AE_FREQ` is wider than the nominal `ADF_C62X_AE_FREQ`, which matters for measured-clock clamping.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62x/adf_drv.c`
c62x PF probe/remove path, structurally the same as c3xxx with one notable difference: BAR storage index starts at 1 when a fuse flag is set, reflecting alternative hardware BAR presentation. It allocates node-local objects, registers with devmgr, reads fuse/strap config, enables PCI and DMA, requests regions, maps BARs, saves state, initializes debugfs, and starts the device. Dependencies are c62x hw data and generic QAT PF services. Risks: the conditional BAR index offset is subtle and easy to break during refactors; cleanup remains manual and multi-stage.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62xvf/Makefile`
Build file for c62x VF support. Produces `qat_c62xvf.o` from the VF probe and VF hw-data sources. It mirrors c3xxx VF packaging.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62xvf/adf_c62xvf_hw_data.c`
VF hw-data initializer for c62x. It is effectively the c3xxx VF pattern with c62x-specific constants and class name: fixed one-AE/one-accelerator topology, VF ISR hooks, VF2PF admin init/shutdown, no-op privileged operations, and gen2 VF PFVF/csr/dc ops. Integration role is identical: expose a minimal VF device model to the common core. Risk note: privileged state is delegated, so failures often surface later through PFVF messaging rather than local checks.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62xvf/adf_c62xvf_hw_data.h`
Minimal c62x VF constants. Defines single-bank VF topology, BAR IDs, and init/cleanup prototypes. Consumers are the c62x VF probe and any shared VF helpers.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62xvf/adf_drv.c`
Manual VF PCI driver for c62x VFs. It mirrors `qat_c3xxxvf/adf_drv.c`: allocate VF device, attach to PF through devmgr, init fixed hw data, create config, enable PCI/DMA, map BARs, init VF2PF completion, debugfs, then `adf_dev_up(..., false)`. Dependencies and risks are the same as the c3xxx VF path: PF presence is assumed, teardown is manual, and no devm safety net exists.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/Makefile`
Top-level common QAT core build map. It defines `intel_qat.o`, sets the default symbol namespace to `CRYPTO_QAT`, and conditionally adds debugfs, SR-IOV, and error-injection objects. This file shows the subsystem boundaries: common device/core logic, per-generation helpers, crypto/compression algorithm glue, PM/RAS/telemetry, and user control. Study note: `adf_gen6_shared.o`, `adf_gen6_ras.o`, and gen6 debugfs pieces are integrated into the shared core, not a standalone gen6 library.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_accel_devices.h`
Central data model header for the QAT subsystem. It defines device names/PCI IDs, capability enums, fuse indexes, BAR/IRQ/MSI-X structs, the large `struct adf_hw_device_data` callback table, `struct adf_accel_dev`, PF/VF state unions, helper macros (`GET_HW_DATA`, `GET_DEV`, CSR accessors), and inline BAR-base accessors. Nearly every source here depends on it; it is the ABI between per-family hw-data code and the common core. Risks/study notes: `adf_hw_device_data` is the real hardware abstraction boundary; many behaviors depend on callbacks being populated correctly, so missing function pointers become latent runtime faults.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_accel_engine.c`
Acceleration-engine firmware lifecycle manager. `adf_ae_init()` allocates loader state and initializes/reset HAL, `adf_ae_fw_load()` requests MMP/UOF blobs and either loads a monolithic object or iterates firmware objects through `uof_get_*` callbacks, `adf_ae_start()`/`adf_ae_stop()` drive HAL start/stop, and shutdown/release tear down firmware and HAL state. Dependencies are firmware loader/HAL interfaces plus hw-data firmware naming/object-selection callbacks. Integration role: converts `adf_hw_device_data` firmware metadata into actual AE microcode loading. Risks: firmware-object loading hard-fails on null object names or AE masks; cleanup paths call both `adf_ae_fw_release()` and `qat_hal_deinit()`, so ownership distinctions matter.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_admin.c`
Admin mailbox transport and command library. It allocates coherent request/constant-table buffers, programs admin mailbox CSRs from `get_admin_info()`, sends synchronous per-AE admin commands with polling, and provides higher-level helpers for firmware init, PM config, heartbeat timer sync, DC capability discovery, RL control, telemetry layout, CNV stats, and anti-rollback SVN queries/commit. Dependencies include admin firmware message structs, heartbeat/config helpers, anti-rollback constants, and hardware-specific admin AE masks/CSR offsets. Integration role: almost all post-firmware initialization and runtime control flows through this file. Risks/study notes: admin messaging is serialized by a mutex and polled with fixed 5s timeout; some features target `admin_ae_mask`, others all service AEs; `const_tab` is embedded firmware configuration data and therefore ABI-sensitive.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_admin.h`
Public admin API header. Declares admin comms setup/teardown and the major firmware control/query helpers used by the common core, PM, RL, TL, heartbeat, CNV, and anti-rollback paths. Integration role is pure interface surface; callers should treat it as the firmware-control contract.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_aer.c`
PCI AER/reset orchestration and fatal-error recovery. It implements `adf_err_handler`, async/sync reset scheduling via workqueues, FLR and secondary-bus reset helpers, device restore/restart sequences, SR-IOV re-enable notifications, and a separate fatal-error worker path for firmware/hardware-reported fatal errors. Dependencies include devmgr lookup, `adf_dev_up/down/restart`, PFVF notifications, arbitration exit, and misc workqueue helpers. Integration role: this is the main reliability path after PCI/AER or internal fatal faults. Risks: many paths assume valid `accel_dev`; restart completion waits are fixed at 10s; `adf_error_detected()` clears bus mastering before teardown, which is correct but easy to overlook when debugging DMA failures.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_anti_rb.c`
Anti-rollback runtime checks. It wraps admin SVN query/commit helpers and implements `adf_anti_rb_check()` by reading a device CSR, decoding status with `FIELD_GET(ADF_SVN_STS_MASK, ...)`, and handling pass/fail/retry/timeout semantics with a retry counter stored in `anti_rb_data`. Dependencies are devmgr lookup, admin SVN commands, anti-rollback hardware callbacks/offsets, and CSR access. Integration role is currently gen6-oriented secure-version enforcement. Risk note: retry state is mutable per device and only reset on PASS or timeout exhaustion.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_anti_rb.h`
Anti-rollback interface/header. Defines status constants, retry delay, query enum (`ARB_*_SVN`), `struct adf_anti_rb_hw_data`, and helper prototypes. It is used by admin, hw-data, and sysfs/security flows. Study note: `ADF_SVN_STS_MASK` consumes low 8 bits, so CSR layout assumptions live here.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_bank_state.c`
Bank CSR snapshot/restore logic for ring-pair migration/reset support. `adf_bank_state_save()` serializes status/interrupt/ring registers through `adf_hw_csr_ops`, while `adf_bank_state_restore()` replays base/config/head/tail state carefully to preserve full/empty semantics and revalidates restored status registers. Dependencies are the CSR-ops abstraction, ETR BAR access, and the `adf_bank_state` layout. Integration role: reusable state preservation across reset/migration on devices that wire `bank_state_save/restore`. Risks/study notes: restoration is deliberately conservative when exception state was present; TX/RX head/tail ordering is subtle and tied to `tx_rx_gap`.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_bank_state.h`
State container for saved bank CSR contents. It defines per-ring snapshots and the full `struct adf_bank_state` layout consumed by save/restore helpers. ABI relevance is high if this state is persisted or shared with migration logic; fields like `reserved*` imply layout stability concerns.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg.c`
In-kernel device configuration database. It maintains per-device sections and key/value entries with rwsem protection, exposes a debugfs seqfile view, and provides add/remove/query helpers (`adf_cfg_dev_add`, `adf_cfg_section_add`, `adf_cfg_add_key_value_param`, `adf_cfg_get_param_value`). Dependencies are minimal: lists, debugfs, and the common device struct. Integration role: all device-service selection and many runtime tunables flow through this mini config store. Risks: key updates are delete-and-readd; value formatting depends on caller-supplied `enum adf_cfg_val_type`; no explicit validation beyond type handling.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg.h`
Internal config-store API and data structures. Defines `adf_cfg_key_val`, `adf_cfg_section`, `adf_cfg_device_data`, and helper prototypes. It is the shared interface for PF probe code, service parsing, debugfs, and the userspace control path.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_common.h`
Shared config constants and public-ish ABI types. Defines string sizes, device count limits, service-type enums, config value types, device-type enum, ioctl numbers, and `struct adf_dev_status_info`. This header bridges kernel control-plane code and userspace-facing ioctl layouts. Risk note: changes here are ABI-sensitive because `adf_ctl_drv.c` copies these structs across the ioctl boundary.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_services.c`
Service-string parsing and normalization layer. It maps strings like `sym`, `asym`, `dc`, `decomp`, `dcc` to a bitmask, validates concurrent-service count and hardware support via `hw_data->services_supported`, converts masks back to canonical strings, and derives composed service enums in `adf_get_service_enabled()`. Dependencies are the config DB, service-name constants, and hw-data support callbacks. Integration role: this file is the semantic gate between config text and hardware scheduling/capability code. Risks/study notes: order and deduplication matter; DCC is treated as an extended service and excluded by some hardware `services_supported()` implementations.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_services.h`
Public service-config API. Defines base, extended, and composed service enums plus helper prototypes and `MAX_NUM_CONCURR_SVC`. Used by hw-data files and common configuration logic. Study note: composed enums start at `SVC_COUNT`, so they are not bitmap bits.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_strings.h`
Central repository of config section/key names and canonical service strings. Used across probe code, config DB, service parsing, sysfs/debugfs, and user control. Integration role is small but critical because mismatched literals would silently break configuration lookups.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_user.h`
Userspace ioctl payload layouts for configuration control. Defines packed linked-list style section/key/value structs and `struct adf_user_cfg_ctl_data`. Consumed by `adf_ctl_drv.c`. Risk note: pointer-shaped fields are carried as unions with padding for compat, so layout stability matters across 32/64-bit userspace.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_clock.c`
Clock/frequency measurement helper. It compares firmware timestamps from `adf_get_fw_timestamp()` against wall-clock intervals with retry thresholds to derive AE frequency, then clamps to device-specific min/max in `adf_dev_measure_clock()`. Dependencies are admin messaging and time helpers. Integration role: older gen2 devices use it to replace nominal clock values with measured ones. Risk/study note: accuracy is intentionally approximate and sensitive to admin-message latency; out-of-range results are silently clamped with only a warning.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_clock.h`
Small clock helper API. Declares device clock measurement and current-time retrieval. Used by hw-data and potentially telemetry/heartbeat code. No hidden logic here.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cnv_dbgfs.c`
Debugfs exporter for compression/translation (CNV) error stats. It queries per-AE stats through admin commands, decodes packed error type/info fields, builds a temporary `cnv_err_stats` array at file open, and prints a table via seq_file. Dependencies are debugfs, admin CNV stat queries, compression capability detection, and error bit definitions. Integration role is observability for compression-capable devices only. Risks: data is snapshot-at-open, not live; non-compression AEs are skipped; error-info sign extension rules depend on error type.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cnv_dbgfs.h`
Header for CNV debugfs hooks. Just exports add/remove helpers used by `adf_dbgfs.c`. Narrow integration surface.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_common_drv.h`
Umbrella internal driver API. It defines driver versioning, device status bits, event enums, service registration structure, major lifecycle/reset/AE/ISR/sysfs/SR-IOV prototypes, and inline helpers to obtain PMISC/ETR/ARAM BAR bases. Nearly all common and per-device code depends on it. Study note: this header is the subsystem’s internal contract surface; status-bit semantics and helper availability are spread across many modules.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_ctl_drv.c`
Userspace control character device for QAT management. It registers `/dev/qat_adf_ctl`, handles ioctls for config injection, device start/stop, device count, and status queries, and also owns subsystem-wide init/exit for misc workqueues, AER, PF/VF workqueues, and crypto/compression service registration. Dependencies include the config DB, device manager, device lifecycle helpers, and user ABI structs. Integration role: this is the administrative control plane for devices after PCI enumeration. Risks/study notes: config ingestion walks user-provided linked lists with fixed section/key limits; stop-all shuts down VFs before PFs; ioctl ABI is brittle by nature.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dbgfs.c`
Debugfs lifecycle manager. `adf_dbgfs_init()/exit()` create/remove persistent per-device debugfs directories and config views; `adf_dbgfs_add()/rm()` manage non-persistent runtime files such as firmware counters, heartbeat, PM, CNV, and telemetry, only for PFs. Dependencies are the various debugfs feature modules and device naming from `adf_accel_devices.h`. Integration role: centralizes what survives device up/down transitions versus full device removal.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dbgfs.h`
Conditional debugfs API wrapper. Exposes real hooks under `CONFIG_DEBUG_FS` and no-op stubs otherwise. Integration significance is that callers can invoke debugfs lifecycle helpers unconditionally.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dc.c`
Generic compression context template builder. It fills a pair of `icp_qat_fw_comp_req` templates for compression and decompression, delegating hardware-specific block construction to `GET_DC_OPS(accel_dev)->build_comp_block/build_decomp_block`. Dependencies are the compression firmware request layout and per-hardware DC ops. Integration role: shared compression datapath setup above generation-specific request encoding. Risk note: algorithm support is only as complete as the device-specific builders; this shared layer always emits stateless session flags and copies the first template to build the second.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dc.h`
Compression helper API and algorithm enum. Defines `enum adf_dc_algo` including ZSTD/LZ4/LZ4S and declares `qat_comp_build_ctx()`. Used by compression code and per-device DC builders. Study note: support in the enum does not guarantee support on each hardware generation.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dev_mgr.c`
Global device registry and ID allocator. It tracks PFs/VFs in `accel_table`, maintains stable-ish VF fake IDs through `vf_id_map`, allocates device IDs, handles attach/detach bookkeeping, exposes lookup helpers by PCI device or id, and implements refcount-based `adf_dev_get()/put()` plus status checks. Dependencies are the common device struct and config constants. Integration role: all probe/remove, ioctl lookup, and PF/VF association depend on this singleton manager. Risks/study notes: VF ID remapping is nontrivial and can shift fake IDs when VFs attach/detach; locking is global; state-lock lifetime is owned here.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_fw_config.h`
Small shared firmware-object configuration header. Defines `enum adf_fw_objs` and `struct adf_fw_config { ae_mask, obj; }`, which per-generation hw-data files use to describe multi-object firmware layouts. This is the type-level bridge between service policy and AE firmware loading.
