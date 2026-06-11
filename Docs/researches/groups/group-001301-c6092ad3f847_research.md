## `sources/bpf-next/drivers/firmware/xilinx/zynqmp.c`
- Purpose: platform firmware driver for Xilinx/AMD ZynqMP, Versal, and Versal Net; exposes a large exported PM/firmware API surface, creates child devices, and publishes sysfs/debug hooks.
- Important symbols: `do_fw_call` indirection selects SMC vs HVC from DT `method`; `zynqmp_pm_invoke_fn()` and `zynqmp_pm_invoke_fw_fn()` pack PM arguments into SMCCC calls; `zynqmp_pm_ret_code()` maps firmware status to Linux errno.
- Feature/config handling: `feature_check_enabled`, `pm_api_features_map`, `ioctl_features`, and `query_features` cache PM feature availability; `__do_feature_check_call()` switches between `PM_FEATURE_CHECK` and `PM_API_FEATURES` by module ID; probe validates PM API and trustzone version and panics on too-old firmware.
- Integration role: provides exported helpers for clocks, resets, pinctrl, FPGA load/status, node power management, secure register access, notifier registration, shutdown, feature config, bootmode, and sysfs attributes (`ggs*`, `pggs*`, `shutdown_scope`, `health_status`, `feature_config_*`); also registers MFD child `zynqmp_power_controller` and optionally `xlnx_event_manager`.
- Risks/study notes: many wrappers write output from `ret_payload` without validating the caller’s pointer beyond some APIs; global caches/state (`sip_svc_version`, `pm_api_version`, feature hash table) are process-wide and mutable; `zynqmp_pm_set_sd_tapdelay()` explicitly documents a firmware API design flaw and works around it via unrestricted `PM_MMIO_WRITE`, which is security-sensitive.

## `sources/bpf-next/drivers/fpga/Kconfig`
- Purpose: top-level FPGA subsystem configuration menu controlling the framework, bridge/region layers, device feature list support, vendor drivers, and KUnit tests.
- Important symbols: `menuconfig FPGA` gates the whole directory; notable options include `FPGA_BRIDGE`, `FPGA_REGION`, `OF_FPGA_REGION`, `FPGA_DFL*`, `FPGA_MGR_ZYNQMP_FPGA`, `FPGA_MGR_VERSAL_FPGA`, and vendor-specific managers/bridges.
- Dependencies/config: options express architecture and feature constraints, e.g. `FPGA_MGR_ZYNQMP_FPGA` depends on `ZYNQMP_FIRMWARE` or `COMPILE_TEST`, `FPGA_DFL` selects bridge/region core, and several drivers require `HAS_IOMEM`, `SPI`, `PCI`, or `OF`.
- Integration role: this file defines which objects in `drivers/fpga/Makefile` can build and which subsystem layers are enabled together.
- Risks/study notes: cross-option behavior matters; `select` is used sparingly for hard requirements but many drivers only `depend on` prerequisites, so missing symbols silently remove functionality.

## `sources/bpf-next/drivers/fpga/Makefile`
- Purpose: build manifest for the FPGA subsystem objects.
- Important symbols: maps `CONFIG_*` symbols to objects, including single-file drivers and composite DFL objects via `dfl-fme-objs` and `dfl-afu-objs`.
- Dependencies/integration: mirrors `Kconfig`; `obj-$(CONFIG_FPGA)` builds core manager, bridge, region, DFL, vendor managers, and `tests/` for `CONFIG_FPGA_KUNIT_TESTS`.
- Study notes: useful as a subsystem map; DFL FME and AFU functionality is split across multiple compilation units linked into `dfl-fme.o` and `dfl-afu.o`.
- Risks: build composition hides feature boundaries unless read with `Kconfig` and the per-file `*_id_table` / `*_ops` registrations.

## `sources/bpf-next/drivers/fpga/altera-cvp.c`
- Purpose: FPGA manager for Intel/Altera CvP over PCIe, loading raw binary bitstreams through PCI config space or BAR-mapped MMIO.
- Important symbols: `struct altera_cvp_conf` stores PCI device, VSEC offset, write path, and version-specific `cvp_priv`; manager ops are `altera_cvp_write_init()`, `altera_cvp_write()`, and `altera_cvp_write_complete()`.
- Versioning/config: V1 uses dummy writes and 4-byte blocks; V2 adds credit throttling (`VSE_CVP_TX_CREDITS`), different clear-state handling, larger 4 KiB blocks, and longer timeouts; global `altera_cvp_chkcfg` enables optional config-error polling via sysfs `chkcfg`.
- Integration role: probes any Altera PCI device, locates vendor-specific capability `0x1172`, conditionally maps BAR0, and registers an `fpga_manager`.
- Risks/study notes: driver manually toggles `PCI_COMMAND_MEMORY` instead of `pci_enable_device()` to tolerate large unassigned BARs; write path assumes 32-bit word access semantics and treats sub-word tails specially; large bitstreams rely on periodic rather than continuous error checking.

## `sources/bpf-next/drivers/fpga/altera-fpga2sdram.c`
- Purpose: bridge driver controlling Altera SoCFPGA FPGA-to-SDRAM connectivity by toggling configured SDRAM ports.
- Important symbols: `struct alt_fpga2sdram_data` stores SDR controller regmap and handoff-derived mask; bridge ops are simple `enable_show`/`enable_set`.
- Dependencies/config: reads handoff mask from system manager register `SYSMGR_ISWGRP_HANDOFF3`; uses syscon regmaps for `"altr,sdr-ctl"` and `"altr,sys-mgr"`; optional DT property `bridge-enable` sets initial state.
- Integration role: registers a single `fpga_bridge` named `fpga2sdram` for use by the FPGA region/reconfiguration flow.
- Risks/study notes: this driver only enables/disables previously configured ports and explicitly does not support live port reconfiguration; correctness depends on bootloader-populated handoff state.

## `sources/bpf-next/drivers/fpga/altera-freeze-bridge.c`
- Purpose: bridge driver for Altera freeze bridge hardware, used to quiesce traffic around partial reconfiguration.
- Important symbols: CSR offsets/status bits for freeze/unfreeze handshakes; `altera_freeze_br_do_freeze()` and `_do_unfreeze()` drive the state machine; `enable_set` chooses timeout from `fpga_image_info`.
- Dependencies/config: uses a memory-mapped CSR resource and checks revision against `FREEZE_CSR_SUPPORTED_VERSION` or `FREEZE_CSR_OFFICIAL_VERSION`.
- Integration role: registers an `fpga_bridge` named `freeze`; bridge state is cached in `priv->enable` and tied to the bridge framework.
- Risks/study notes: illegal-request handling is built into the polling loop; repeated enable/disable relies on hardware status bits remaining coherent, and failure paths may leave control bits transiently asserted until the cleanup write.

## `sources/bpf-next/drivers/fpga/altera-hps2fpga.c`
- Purpose: bridge driver for SoCFPGA HPS<->FPGA paths (`hps2fpga`, `lwhps2fpga`, `fpga2hps`), combining reset control with L3 remap visibility.
- Important symbols: `struct altera_hps2fpga_data` includes reset, optional L3 regmap, remap mask, and clock; `_alt_hps2fpga_enable_set()` asserts/deasserts reset and updates cached `l3_remap_shadow`.
- Dependencies/config: DT match data selects bridge personality; obtains reset control from DT, clock via `devm_clk_get()`, and `altr,l3regs` syscon for bridges needing remap bits; optional `bridge-enable` property sets initial state.
- Integration role: registers named `fpga_bridge` instances for SoCFPGA region programming flows.
- Risks/study notes: `device_get_match_data()` returns pointers to static templates, and probe mutates those structures in place; that works only if one instance per match-data object is assumed.

## `sources/bpf-next/drivers/fpga/altera-pr-ip-core-plat.c`
- Purpose: thin platform wrapper for the Altera partial reconfiguration IP core library driver.
- Important symbols: `alt_pr_platform_probe()` ioremaps resource 0 and delegates to `alt_pr_register()`.
- Dependencies/config: DT compatible is `"altr,a10-pr-ip"`; actual manager logic lives in `altera-pr-ip-core.c`.
- Integration role: converts a platform resource into a registered FPGA manager device.
- Risks/study notes: almost no policy here; failures are entirely probe-time MMIO mapping or downstream registration failures.

## `sources/bpf-next/drivers/fpga/altera-pr-ip-core.c`
- Purpose: FPGA manager for Altera Partial Reconfiguration IP, writing a partial bitstream into a CSR/data port pair.
- Important symbols: CSR state bits (`ALT_PR_CSR_STATUS_*`, `ALT_PR_CSR_PR_START`), manager ops `alt_pr_fpga_write_init/write/write_complete`, and exported helper `alt_pr_register()`.
- Dependencies/config: requires `FPGA_MGR_PARTIAL_RECONFIG` flag; `write_init` rejects full reconfiguration and sets the PR start bit; `write_complete` polls up to `config_complete_timeout_us`.
- Integration role: reusable core used by the platform wrapper; registers a manager with `devm_fpga_mgr_register()`.
- Risks/study notes: the data path casts the input buffer to `u32 *` and handles trailing bytes by masking the next word; state/error reporting is entirely CSR-derived and any unsupported CSR state falls back to `FPGA_MGR_STATE_UNKNOWN` plus logging.

## `sources/bpf-next/drivers/fpga/altera-ps-spi.c`
- Purpose: FPGA manager for Altera passive-serial configuration over SPI with GPIO handshaking.
- Important symbols: device timing tables `c5_data` and `a10_data`; GPIOs `nconfig`, `nstat`, optional `confd`; manager ops `write_init`, `write`, `write_complete`.
- Dependencies/config: DT or SPI ID selects timing profile; unsupported `FPGA_MGR_PARTIAL_RECONFIG` is rejected; if `FPGA_MGR_BITSTREAM_LSB_FIRST` is absent, `rev_buf()` bit-reverses payload bytes in-place before `spi_write()`.
- Integration role: bridges the generic FPGA manager framework to SPI-based raw binary programming.
- Risks/study notes: `write()` mutates the input buffer when reversing bits, which is safe only if the framework provides writable memory; completion relies on status/CONF_DONE GPIOs and sends one dummy byte to create extra DCLK edges.

## `sources/bpf-next/drivers/fpga/dfl-afu-dma-region.c`
- Purpose: DMA-region manager for DFL AFU devices, pinning user memory, DMA-mapping it, and tracking mapped regions in an rbtree.
- Important symbols: `afu_dma_map_region()` validates page alignment, pins pages, requires physically contiguous pages, maps them with `dma_map_page()`, and inserts a `dfl_afu_dma_region`; `afu_dma_unmap_region()` removes only non-`in_use` regions.
- Dependencies/integration: stores regions in `struct dfl_afu::dma_regions`; uses `account_locked_vm()`, `pin_user_pages_fast()`, and parent DMA ops from `dfl_fpga_fdata_to_parent()`.
- Risks: only physically contiguous pinned user memory is accepted, which is restrictive and user-visible; region teardown depends on current task `mm` for `account_locked_vm`; failure/unmap ordering is careful but any misuse of `in_use` by other code would leak mappings.
- Study notes: lookup semantics distinguish exact-start (`size == 0`) from containment lookup; overlap prevention happens in `afu_dma_region_add()`.

## `sources/bpf-next/drivers/fpga/dfl-afu-error.c`
- Purpose: DFL AFU port error-management feature exposing sysfs error state and IRQ-related ioctls.
- Important symbols: port error registers (`PORT_ERROR`, `PORT_FIRST_ERROR`, malformed request registers); `afu_port_err_clear()` masks errors, halts the port via `__afu_port_disable()`, clears matching error bits, then reenables the port.
- Dependencies/integration: feature is conditionally visible through `port_err_group` only when `PORT_FEATURE_ID_ERROR` is enumerated; feature ops provide `.init`, `.uinit`, and `.ioctl`.
- Risks/study notes: clear operation is strict and returns `-EINVAL` if user-supplied value does not match the live error register; if the device is in AP6 low-power state, clears are blocked.

## `sources/bpf-next/drivers/fpga/dfl-afu-main.c`
- Purpose: main DFL AFU character device and feature driver, handling port reset, feature sysfs, MMIO region exposure, DMA map/unmap ioctls, and feature subdriver dispatch.
- Important symbols: `__afu_port_disable()` / `__afu_port_enable()` manage soft-reset with `disable_count`; `afu_ioctl()` handles API version, region info, DMA map/unmap, then delegates unknown commands to feature ops; `afu_mmap()` maps approved MMIO regions noncached.
- Dependencies/integration: depends on helpers from `dfl-afu-region.c`, `dfl-afu-dma-region.c`, and subfeatures from error/STP/UINT tables; registers `dfl_fpga_port_ops` so bridge code can toggle ports.
- Risks: port reset is allowed even during DMA/PR and relies on recoverability guarantees in comments; `afu_release()` resets the port and destroys DMA regions once the last fd closes, so user-visible lifetime is bound to file ownership.
- Study notes: sysfs groups are split into header, AFU GUID, and errors; some attributes are revision-gated (`userclk_*` only for port revision 0).

## `sources/bpf-next/drivers/fpga/dfl-afu-region.c`
- Purpose: MMIO-region bookkeeping for AFU devices.
- Important symbols: `afu_mmio_region_add()` assigns monotonically increasing file offsets, page-aligns region size for offset accounting, and increments `num_regions`; getters support lookup by index or by offset/size containment.
- Dependencies/integration: regions live in `struct dfl_afu::regions` and are consumed by `DFL_FPGA_PORT_GET_REGION_INFO` and `mmap`.
- Risks/study notes: destruction uses `devm_kfree()` on list entries but does not reset counters/list heads; callers rely on whole-device lifetime rather than reuse after destroy.
- Study notes: region `size` remains original resource size while file-offset spacing uses `PAGE_ALIGN(size)`.

## `sources/bpf-next/drivers/fpga/dfl-afu.h`
- Purpose: shared internal header for AFU MMIO/DMA region management and port-error exports.
- Important symbols: `struct dfl_afu_mmio_region`, `struct dfl_afu_dma_region`, and `struct dfl_afu`; function prototypes for region/DMA helpers and port enable/disable.
- Dependencies/integration: pulls in `dfl.h` and `linux/mm.h`; used across AFU split compilation units.
- Study notes: `dfl_afu` is intentionally small, holding only region bookkeeping and `num_umsgs`; DFL core state stays in `dfl_feature_dev_data`.
- Risks: `in_use` in DMA regions is declared here but manipulated elsewhere, so lifetime correctness depends on external coordination not shown in this subset.

## `sources/bpf-next/drivers/fpga/dfl-fme-br.c`
- Purpose: FPGA bridge adapter for DFL FME ports, translating bridge enable/disable requests into DFL port operations.
- Important symbols: `struct fme_br_priv` caches platform data, optional resolved `port_fdata`, and borrowed `port_ops`; `fme_bridge_enable_set()` lazy-resolves the target port then calls `ops->enable_set`.
- Dependencies/integration: depends on container-device port lookup (`dfl_fpga_cdev_find_port_data`) and the AFU-registered `dfl_fpga_port_ops`; registers bridge `"DFL FPGA FME Bridge"`.
- Risks/study notes: lookup is deferred until first bridge use; if the target port or its ops are absent, bridge enable fails at runtime rather than probe time.

## `sources/bpf-next/drivers/fpga/dfl-fme-error.c`
- Purpose: FME global error-management feature exposing PCIe/FME/RAS error state, injection control, masking, and IRQ ioctls.
- Important symbols: sysfs RW entries for `pcie0_errors`, `pcie1_errors`, `fme_errors`, `inject_errors`; RO entries for nonfatal/catfatal/first/next errors; `fme_err_mask()` globally masks or unmasks error sources.
- Dependencies/integration: feature group `fme_global_err_group` is visible only if `FME_FEATURE_ID_GLOBAL_ERR` is enumerated; feature ops init/uninit manage masks and ioctl delegates IRQ setup.
- Risks/study notes: clear operations require the written value to match the current error register; revision 0 hardware permanently masks `MBP_ERROR` as a documented workaround.

## `sources/bpf-next/drivers/fpga/dfl-fme-main.c`
- Purpose: main DFL FME character device and feature driver, exposing top-level FME sysfs, hwmon subfeatures, and ioctl dispatch for port assignment/release and subfeature operations.
- Important symbols: header sysfs attributes (`ports_num`, `bitstream_id`, `bitstream_metadata`, `cache_size`, `fabric_version`, `socket_id`); feature tables include PR mgmt, global errors, thermal, power, and perf.
- Dependencies/integration: registers feature ops and file ops with DFL core; thermal/power features create hwmon devices, while FME open/release manage device-use counts and IRQ triggers.
- Risks/study notes: ioctl surface is thin and mostly delegated; `fme_dev_init()` only allocates private `struct dfl_fme`, with region/bridge/mgr children created later by PR management feature init.
- Study notes: hwmon scaling uses `MILLI` for temperature and `MICRO` for power, matching Linux hwmon unit conventions.

## `sources/bpf-next/drivers/fpga/dfl-fme-mgr.c`
- Purpose: FPGA manager implementation for FME partial reconfiguration hardware.
- Important symbols: PR register block (`FME_PR_CTRL/STS/DATA/ERR/INTFC_ID_*`); manager ops `fme_mgr_write_init()`, `fme_mgr_write()`, `fme_mgr_write_complete()`, and `fme_mgr_status()`.
- Dependencies/config: supports only `FPGA_MGR_PARTIAL_RECONFIG`; `write_init` resets the PR engine, waits for idle, clears prior errors, and sets `region_id`; `write` consumes 32-bit words while polling PR credit; probe records manager compatibility ID from interface ID registers.
- Integration role: child device created by FME PR management; registered with `devm_fpga_mgr_register_full()`.
- Risks/study notes: bitstream size must be 4-byte aligned at write time or the driver errors out; status is sticky through `priv->pr_error`, so manager status reports the last PR failure until replaced.

## `sources/bpf-next/drivers/fpga/dfl-fme-perf.c`
- Purpose: perf PMU driver for FME global performance counters across clock, cache, fabric, VT-d, and VT-d SIP domains.
- Important symbols: PMU config encoding uses `event`, `evtype`, and `portid`; per-domain `fme_perf_event_ops` validate event legality and read counters; `fme_perf_pmu_register()` installs a named PMU (`dfl_fme%d`).
- Dependencies/integration: uses `perf_pmu_register`, CPU hotplug callbacks, and dynamic event attribute groups; some events are only visible for `GLOBAL_IPERF` vs `GLOBAL_DPERF`.
- Risks: fabric counters are shared and modeful, so concurrent events with different `portid` modes are rejected with `-EOPNOTSUPP`; the PMU is CPU-pinned and migrated on CPU hotplug; counter reads depend on event-code latching and timeout polling.
- Study notes: `fme_read_perf_cntr_reg()` works around split 32-bit `readq` implementations; empty `"events"` group is populated via `pmu->attr_update`.

## `sources/bpf-next/drivers/fpga/dfl-fme-pr.c`
- Purpose: FME partial-reconfiguration management feature that creates child manager/bridge/region devices and services userspace PR ioctl requests.
- Important symbols: `fme_pr()` copies a `dfl_fpga_fme_port_pr` request from userspace, aligns buffer length to 4 bytes, allocates `fpga_image_info`, resolves the port’s `fpga_region`, and calls `fpga_region_program_fpga()`.
- Dependencies/integration: creates `dfl-fme-mgr`, `dfl-fme-bridge`, and `dfl-fme-region` platform children per implemented port using FME capability registers; private `struct dfl_fme` tracks region and bridge lists.
- Risks: userspace bitstream buffer is copied into `vmalloc` memory and then also attached to `region->info`, while local cleanup unconditionally `vfree()`s the buffer after programming; ownership/lifetime must therefore be understood through `fpga_region_program_fpga()` semantics not shown here.
- Study notes: after programming, any acquired bridges are explicitly released so userspace can manually disable/re-enable between runs.

## `sources/bpf-next/drivers/fpga/dfl-fme-pr.h`
- Purpose: internal declarations for FME PR child devices and platform data.
- Important symbols: `struct dfl_fme_region`, `struct dfl_fme_bridge`, and platform-data structs `dfl_fme_region_pdata`, `dfl_fme_br_pdata`, `dfl_fme_mgr_pdata`; child device names `DFL_FPGA_FME_MGR/BRIDGE/REGION`.
- Dependencies/integration: shared by FME PR management, manager, bridge, and region drivers.
- Study notes: `region_id` exists in `dfl_fme_region_pdata` but the creator in this subset does not populate it explicitly; region programming instead uses the runtime `port_id`.
- Risks: platform-data contracts are informal C structs, so producer/consumer mismatches are easy to miss at compile time.

## `sources/bpf-next/drivers/fpga/dfl-fme-region.c`
- Purpose: FPGA region driver for DFL FME partial-reconfiguration regions.
- Important symbols: `fme_region_get_bridges()` resolves the single bridge device into the region bridge list; probe fetches the associated manager via `fpga_mgr_get()` and registers a region with `fpga_region_register_full()`.
- Dependencies/integration: consumes `dfl_fme_region_pdata` produced by PR management; region inherits `compat_id` from the manager.
- Risks/study notes: probe defers until the manager exists; remove must both unregister the region and `fpga_mgr_put()` the manager reference.

## `sources/bpf-next/drivers/fpga/dfl-fme.h`
- Purpose: shared internal header for FME split drivers.
- Important symbols: `struct dfl_fme` holds child manager plus bridge/region lists; extern declarations expose PR, error, and perf feature ops/tables.
- Dependencies/integration: included by FME main, PR, and error/perf code.
- Study notes: the header shows that FME private state is mainly orchestration metadata; actual register-level logic lives in subfeature translation units.
- Risks: list lifecycle is managed across multiple feature init/uinit paths, so ordering assumptions matter.
