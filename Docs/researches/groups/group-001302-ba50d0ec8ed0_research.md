## `sources/bpf-next/drivers/fpga/dfl-n3000-nios.c`
- Purpose: DFL subdriver for Intel PAC N3000’s Nios private feature. It exposes Nios/retimer state via sysfs and instantiates an Altera SPI controller used to reach the MAX10 BMC.
- Important symbols: `struct n3000_nios`, indirect Nios register definitions (`N3000_NS_*`, `N3000_NIOS_*`), sysfs attrs `nios_fw_version`, `retimer_A_mode`, `retimer_B_mode`, `fec_mode`, and probe/remove via `n3000_nios_probe()` / `n3000_nios_remove()`.
- Dependencies: Uses the DFL bus (`struct dfl_device`), `regmap` over a custom MMIO regbus (`n3000_nios_reg_read/write`), 64-bit MMIO accessors (`readq/writeq`), and registers a child `subdev_spi_altera` platform device with `m10_n3000_info`.
- Integration role: Bridges a private FPGA feature into normal Linux abstractions. It waits for Nios retimer init handoff, optionally seeds FEC mode, then exposes SPI so the BMC/flash path can be used even when retimer init failed.
- Risks: Hardware sequencing is subtle. `n3000_nios_init_done_check()` intentionally tolerates missing firmware and failed retimer init, so higher layers can still reach the BMC; callers must not assume healthy retimer state just because probe succeeded. Polling uses loop-count timeouts for performance, so behavior is hardware-latency-sensitive.
- Study notes: The driver’s key design choice is graceful degradation: it keeps SPI/BMC access available for card recovery. FEC mode is read-only from sysfs and always initialized to RS for all links in current code.

## `sources/bpf-next/drivers/fpga/dfl-pci.c`
- Purpose: PCI transport driver for DFL-based FPGA devices. It enables the PCI function, allocates MSI-X vectors, discovers DFL regions, and asks the DFL core to enumerate feature devices.
- Important symbols: PCI ID table `cci_pcie_id_tbl`, IRQ helpers `cci_pci_alloc_irq()` / `cci_pci_create_irq_table()`, DFL discovery paths `find_dfls_by_vsec()` and `find_dfls_by_default()`, enumeration entry `cci_enumerate_feature_devs()`, SR-IOV hook `cci_pci_sriov_configure()`.
- Dependencies: PCI core, DMA mask setup, DFL core APIs from `dfl.h` such as `dfl_fpga_enum_info_*()`, `dfl_fpga_feature_devs_enumerate()`, and PF/VF port reconfiguration helpers.
- Integration role: This is the top-level hardware entry point for many Intel/Silicom accelerator cards. It translates PCI resources and interrupts into DFL enumeration info consumed by `drivers/fpga/dfl.c`.
- Risks: Discovery trusts either Intel VSEC metadata or BAR0 DFH layout; malformed VSEC/BAR metadata returns hard errors. SR-IOV enable/disable depends on released port count matching VF count, so PF/VF orchestration errors surface here.
- Study notes: The two discovery modes matter. VSEC-based discovery is explicit and modern; the fallback walks FME/Port headers directly from BAR0 and FME port-offset registers.

## `sources/bpf-next/drivers/fpga/dfl.c`
- Purpose: Core DFL framework. It defines the DFL bus, enumerates FIUs/private features from DFH lists, creates platform devices and `dfl_device` children, manages char-device numbering, port ops, interrupts, and SR-IOV-related port release/assign flows.
- Important symbols: DFL bus callbacks (`dfl_bus_match/probe/remove/uevent`), feature enumeration pipeline (`parse_feature_list()`, `create_feature_instance()`, `build_info_commit_dev()`), container APIs `dfl_fpga_feature_devs_enumerate()` / `dfl_fpga_feature_devs_remove()`, IRQ/eventfd binding `dfl_fpga_set_irq_triggers()`.
- Dependencies: Internal DFL definitions from `dfl.h`, FPGA region framework (`fpga_region_register()`), Linux bus/device core, IDA/IDR, eventfd, and platform devices.
- Integration role: Central orchestration layer between transport drivers like `dfl-pci.c`, per-feature platform drivers, and the exported DFL bus used by private-feature subdrivers such as `dfl-n3000-nios.c`.
- Risks: Enumeration logic mixes DFHv0 and DFHv1 semantics, relative/absolute CSR addressing, private-feature size workarounds, and per-feature IRQ extraction. A malformed DFH chain can fail late after partial device creation, though cleanup paths are present.
- Study notes: The file has two parallel abstractions: platform devices per FIU (`dfl-fme`, `dfl-port`) and bus devices per private subfeature (`struct dfl_device`). Also note the global port-ops registry, which exists specifically so hidden/released ports remain operable for FME workflows.

## `sources/bpf-next/drivers/fpga/dfl.h`
- Purpose: Shared internal header for DFL framework and DFL-based drivers. It defines DFH register layouts, feature IDs, core structs, helper macros, and exported DFL APIs.
- Important symbols: DFH/DFHv1 field macros, FIU and private feature IDs, `struct dfl_feature`, `struct dfl_feature_dev_data`, `struct dfl_fpga_cdev`, `struct dfl_fpga_port_ops`, feature iteration macro `dfl_fpga_dev_for_each_feature()`.
- Dependencies: Linux FPGA region framework, eventfd, platform devices, IRQ/polling helpers, and public `linux/dfl.h`.
- Integration role: Shared contract between the DFL core, PCI transport, per-feature platform drivers, and DFL bus drivers. It encodes the ABI of internal feature enumeration.
- Risks: Many helpers assume valid initialized objects and use `WARN_ON()` rather than defensive recovery. DFH constants and resource semantics are hardware-facing, so mistakes here affect every DFL consumer.
- Study notes: `FEATURE_ID_FIU_HEADER` and `FEATURE_ID_AFU` are synthetic IDs used by the framework, not raw private-feature IDs. The header is the quickest map of DFL object model boundaries.

## `sources/bpf-next/drivers/fpga/fpga-bridge.c`
- Purpose: Core FPGA bridge framework. It registers bridge devices, provides exclusive get/put APIs, sysfs state/name exposure, and helper operations on lists of bridges.
- Important symbols: `fpga_bridge_enable()/disable()`, `of_fpga_bridge_get()`, `fpga_bridge_get()`, bridge list helpers `fpga_bridges_enable/disable/put()`, registration API `__fpga_bridge_register()`.
- Dependencies: Class/device core, OF lookup helpers, module refcounting, and bridge ops from `linux/fpga/fpga-bridge.h`.
- Integration role: Used by FPGA regions to freeze/unfreeze paths around reconfiguration; region code operates on lists of these bridge objects instead of device-specific code.
- Risks: Exclusivity is `mutex_trylock()` based, so callers get `-EBUSY` rather than blocking. `fpga_bridges_enable/disable()` do not roll back partial progress on failure.
- Study notes: The framework is intentionally thin. Actual bridge semantics live in low-level `br_ops`; this file mostly standardizes lifetime, lookup, and sequencing.

## `sources/bpf-next/drivers/fpga/fpga-mgr.c`
- Purpose: Core FPGA manager framework. It standardizes image loading from firmware, linear buffers, or scatterlists, tracks manager state, exposes sysfs, and manages manager device registration.
- Important symbols: `fpga_mgr_load()`, `fpga_mgr_buf_load_*()` family, header parsing helpers, manager lookup/lock APIs, registration APIs `__fpga_mgr_register*()` and devm variants.
- Dependencies: Firmware loader, SG APIs, class/device core, and low-level manager ops (`write_init`, `write`, `write_sg`, `parse_header`, `write_complete`, `state`, `status`).
- Integration role: Central execution engine for all specific FPGA manager drivers in this directory. Region code calls into this file to actually push bitstreams.
- Risks: Header parsing is driver-defined and may require temporary copies for SG inputs; invalid `header_size` / `data_size` can cause early failure. The “fast path” differs depending on whether a manager implements `write` or `write_sg`.
- Study notes: The framework supports richer bitstream formats than a plain byte stream. `skip_header`, `initial_header_size`, and SG fallback behavior are the key extension points to understand manager-specific loaders.

## `sources/bpf-next/drivers/fpga/fpga-region.c`
- Purpose: Core FPGA region framework. A region binds a manager plus zero or more bridges and provides the sequencing for safe reprogramming.
- Important symbols: `fpga_region_program_fpga()`, region registration APIs `__fpga_region_register*()`, class lookup `fpga_region_class_find()`, compat-id sysfs attribute.
- Dependencies: FPGA bridge and manager frameworks, device/class core, module refcounting.
- Integration role: High-level orchestration layer. It obtains exclusive region and manager ownership, gathers bridges, disables them, loads the bitstream through the manager, then re-enables bridges.
- Risks: Bridge disable/enable is not transactional; failures can leave bridge state changed. Successful programming intentionally leaves bridge references held if `get_bridges` supplied them, pushing cleanup responsibility to caller/lifecycle hooks.
- Study notes: This file is small but critical: it defines the standard “disable bridges -> program -> enable bridges” contract used by DT overlay reconfiguration.

## `sources/bpf-next/drivers/fpga/ice40-spi.c`
- Purpose: FPGA manager driver for Lattice iCE40 over slave SPI with GPIO-managed reset and CDONE monitoring.
- Important symbols: `struct ice40_fpga_priv`, `ice40_fpga_ops_write_init()`, `ice40_fpga_ops_write()`, `ice40_fpga_ops_write_complete()`, speed limits `ICE40_SPI_MAX_SPEED/MIN_SPEED`.
- Dependencies: SPI core, GPIO descriptors, FPGA manager framework, OF/SPI device matching.
- Integration role: Concrete low-level manager implementation plugged into `fpga-mgr.c`; board integration supplies SPI mode/speed and `reset`/`cdone` GPIOs.
- Risks: No partial reconfiguration support. Reset/programming relies on precise bus locking and delays; CDONE checks are strict and fail the load if reset or post-write activation looks wrong.
- Study notes: `write_complete()` sends 49 clock pulses as zero padding to activate the firmware; that device-specific postamble is the important hardware quirk here.

## `sources/bpf-next/drivers/fpga/intel-m10-bmc-sec-update.c`
- Purpose: Secure firmware update driver for Intel MAX10 BMC devices, built on the firmware-upload subsystem and M10 BMC regmap access.
- Important symbols: `struct m10bmc_sec`, `m10bmc_sec_prepare()`, `m10bmc_sec_fw_write()`, `m10bmc_sec_poll_complete()`, cancel/cleanup hooks, sysfs security attributes for root-entry hashes, canceled CSKs, and flash count.
- Dependencies: `intel-m10-bmc` core interfaces, `regmap`, firmware upload framework, xarray for unique firmware-upload names, and CSR map data supplied by the parent MFD.
- Integration role: Provides secure remote-system-update flow and security introspection for Intel accelerator boards; uses device-specific RSU status decoding through `m10sec_n3000_ops` / `m10sec_n6000_ops`.
- Risks: Update sequencing is state-machine heavy and hardware-specific. Asynchronous cancel only sets a flag; actual register writes happen synchronously later. Flash write locking is optional and depends on `flash_bulk_ops`.
- Study notes: The code separates transport (`m10bmc_sec_read/write`) from RSU protocol. The sysfs “security” group is evidence/debug focused; the firmware-upload path is the active update mechanism.

## `sources/bpf-next/drivers/fpga/lattice-sysconfig-spi.c`
- Purpose: SPI transport binding for the generic Lattice sysCONFIG programming core.
- Important symbols: SPI callbacks `sysconfig_spi_cmd_transfer()`, `sysconfig_spi_bitstream_burst_init()`, `sysconfig_spi_bitstream_burst_write()`, `sysconfig_spi_bitstream_burst_complete()`, and `sysconfig_spi_probe()`.
- Dependencies: SPI core, OF/SPI ID matching, and the shared `sysconfig_probe()` entry from `lattice-sysconfig.c`.
- Integration role: Supplies transport-specific callbacks and speed validation, then delegates the FPGA-manager behavior to the generic sysCONFIG core.
- Risks: SPI bus is explicitly locked across the bitstream burst and only released in `_complete()`. Error handling must preserve that invariant; init path unlocks on immediate failure.
- Study notes: This is a thin adapter. Most real protocol logic is in `lattice-sysconfig.c`; this file mainly owns SPI bus lifetime and max-speed policy.

## `sources/bpf-next/drivers/fpga/lattice-sysconfig.c`
- Purpose: Generic Lattice sysCONFIG programming engine independent of bus type.
- Important symbols: command/status helpers (`sysconfig_cmd_*`, `sysconfig_read_status`, `sysconfig_poll_busy`), refresh/ISC flow (`sysconfig_refresh`, `sysconfig_isc_init`, `sysconfig_isc_finish`), manager ops `sysconfig_ops_*`, exported `sysconfig_probe()`.
- Dependencies: FPGA manager framework, GPIO descriptors, bus-specific callbacks supplied via `struct sysconfig_priv`, and constants from `lattice-sysconfig.h`.
- Integration role: Implements the shared bitstream load state machine for sysCONFIG-capable Lattice parts; transport drivers only provide command and burst-write primitives.
- Risks: Cleanup on failure always erases and refreshes, which is correct for recovery but destructive to current configuration. GPIO-based and command-only refresh modes diverge and must match board wiring.
- Study notes: The abstraction split is clean: this file owns protocol phases and DONE/BUSY semantics, while bus bindings own byte transport and chip-select behavior.

## `sources/bpf-next/drivers/fpga/lattice-sysconfig.h`
- Purpose: Shared protocol constants and callback struct for the Lattice sysCONFIG core.
- Important symbols: command byte sequences (`SYSCONFIG_ISC_ENABLE`, `SYSCONFIG_LSC_REFRESH`, etc.), status masks, poll timeouts, and `struct sysconfig_priv`.
- Dependencies: Assumes inclusion from code that already has GPIO and device types available.
- Integration role: Defines the narrow contract between generic sysCONFIG logic and bus-specific implementations.
- Risks: Command arrays and status bit meanings are pure hardware protocol; any mismatch breaks every sysCONFIG transport consumer.
- Study notes: `struct sysconfig_priv` shows the intended porting surface: one command path plus a three-stage burst-write lifecycle.

## `sources/bpf-next/drivers/fpga/machxo2-spi.c`
- Purpose: FPGA manager driver for Lattice MachXO2 over slave SPI.
- Important symbols: command opcodes/macros, status parsing (`get_status()`, `wait_until_not_busy()`), cleanup path `machxo2_cleanup()`, manager ops `machxo2_write_init/write/write_complete`.
- Dependencies: SPI core, FPGA manager framework, OF/SPI matching.
- Integration role: Another concrete low-level manager implementation, using page-based SPI programming (`MACHXO2_PAGE_SIZE` = 16 bytes) and refresh/program-done commands.
- Risks: Payload must be a multiple of 16 bytes or write fails. Busy polling is loop-count based, not elapsed-time based; timing margins and device behavior matter.
- Study notes: The driver uses repeated `LSC_PROGINCRNV` page writes and explicit `ISC_PROGRAMDONE`/`LSC_REFRESH` finishing. Cleanup erases and refreshes on some failures.

## `sources/bpf-next/drivers/fpga/microchip-spi.c`
- Purpose: FPGA manager driver for Microchip PolarFire programming over slave SPI.
- Important symbols: `struct mpf_priv`, header parser `mpf_ops_parse_header()`, status path `mpf_read_status()/mpf_poll_status()`, program-mode flow `mpf_ops_write_init/write/write_complete`.
- Dependencies: SPI core, FPGA manager framework, OF/SPI matching, unaligned access helpers.
- Integration role: Supports framed bitstream writes (`MPF_SPI_FRAME_SIZE` = 16) and richer image-header parsing through the generic manager framework’s `parse_header` support.
- Risks: Bitstream framing is strict; write rejects sizes not divisible by 16. Header parsing depends on format-specific offsets and 22-bit packed component sizes, so malformed images can misparse.
- Study notes: This is a good example of why `fpga-mgr.c` has `initial_header_size`, `skip_header`, and `parse_header`: the image format is structured, and only the actual bitstream frames are written.

## `sources/bpf-next/drivers/fpga/of-fpga-region.c`
- Purpose: Device-tree integration for FPGA regions, including overlay-triggered reconfiguration.
- Important symbols: `of_fpga_region_get_mgr()`, `of_fpga_region_get_bridges()`, overlay parser `of_fpga_region_parse_ov()`, overlay notifier `of_fpga_region_notify()`, platform driver probe/remove.
- Dependencies: OF core, overlay notifier API, FPGA region/manager/bridge frameworks, platform bus.
- Integration role: Turns DT `fpga-region` nodes and overlays into runtime FPGA programming requests with optional bridge lists and manager inheritance from parent regions.
- Risks: Overlay validation is strict: child regions in an overlay may not specify `firmware-name`. Bridge lookup can fail with `-EBUSY` if a parent bridge is already in use.
- Study notes: The main flow is “parse overlay properties -> allocate `fpga_image_info` -> call `fpga_region_program_fpga()` before overlay applies”. It couples DT reconfiguration with the generic region sequencing.

## `sources/bpf-next/drivers/fpga/socfpga-a10.c`
- Purpose: FPGA manager driver for Arria 10 SoCFPGA partial reconfiguration through FPGA Manager registers.
- Important symbols: `struct a10_fpga_priv`, config-width/CD-ratio helpers, `socfpga_a10_fpga_write_init()`, data path `socfpga_a10_fpga_write()`, completion `socfpga_a10_fpga_write_complete()`, manager state reader.
- Dependencies: MMIO `regmap`, dedicated FPGA data aperture, clock framework, platform/OF binding, FPGA manager core.
- Integration role: Hardware-specific manager for A10 SoCs; it interprets RBF header words to derive encryption/compression and choose CD ratio before streaming PR data.
- Risks: The code only accepts partial reconfiguration (`FPGA_MGR_PARTIAL_RECONFIG`), otherwise returns `-EINVAL`. Header offsets for encryption/compression are hard-coded word indices and must match the bitstream format.
- Study notes: The notable logic is `socfpga_a10_fpga_set_cdratio()`: programming timing depends on both bitstream format and bus width, not just device mode pins.

## `sources/bpf-next/drivers/fpga/socfpga.c`
- Purpose: FPGA manager driver for older Altera SoCFPGA devices using FPGA Manager registers and an IRQ-assisted config-done path.
- Important symbols: `struct socfpga_fpga_priv`, mode table `cfgmgr_modes[]`, reset/config sequencing (`socfpga_fpga_reset()`, `socfpga_fpga_ops_configure_*()`), IRQ handler `socfpga_fpga_isr()`.
- Dependencies: MMIO, IRQ framework, OF resources/IRQ lookup, FPGA manager framework, completion API.
- Integration role: Full-configuration manager for SoCFPGA, mapping hardware MSEL mode pins into control-register settings and pushing data through a data aperture.
- Risks: No partial reconfiguration support. Several waits use short polling/timeout loops; failure modes surface as `-ETIMEDOUT` with limited diagnostics. Mode support is table-driven and rejects unsupported MSEL values.
- Study notes: Compared with `socfpga-a10.c`, this driver is more reset/IRQ centric and less header-aware; configuration width and CD ratio come from hardware mode pins via `cfgmgr_modes[]`.

## `sources/bpf-next/drivers/fpga/stratix10-soc.c`
- Purpose: FPGA manager driver for Stratix 10 / Agilex SoCs using the privileged Stratix10 service-layer mailbox rather than direct register access.
- Important symbols: `struct s10_priv`, service buffer pool `svc_bufs[]`, callback `s10_receive_callback()`, init/data/status operations `s10_ops_write_init/write/write_complete`, helper `s10_svc_send_msg()`.
- Dependencies: Intel Stratix10 service-layer client API, completions, OF platform population, FPGA manager framework.
- Integration role: Offloads FPGA programming to EL3/firmware services. The driver chunks bitstream data into service-owned buffers and tracks async completion/status bits returned by the service layer.
- Risks: Complex async state handling. Buffer locks use bitlocks and callbacks; logic depends on timely service-layer `BUFFER_DONE` / `COMPLETED` notifications. Timeouts are jiffies-based and can fail if firmware is slow or unresponsive.
- Study notes: This is the least direct manager in the set: the Linux driver is primarily a mailbox client plus buffer scheduler. `s10_init()` also conditionally populates devices under the `svc` DT node before registering the platform driver.

## `sources/bpf-next/drivers/fpga/tests/Kconfig`
- Purpose: Kconfig entry for FPGA subsystem KUnit tests.
- Important symbols/config: `config FPGA_KUNIT_TESTS`, depends on `FPGA && FPGA_REGION && FPGA_BRIDGE && KUNIT=y`, defaults to `KUNIT_ALL_TESTS`.
- Dependencies: Test coverage is only enabled when the FPGA core, region, and bridge frameworks are built and KUnit is enabled.
- Integration role: Build-time switch controlling compilation of the test objects in `drivers/fpga/tests/Makefile`.
- Risks: The indentation on `help` uses a tab/space mix as shown; functionally it is still a standard Kconfig stanza, but formatting is worth preserving carefully in edits.
- Study notes: Tests are framework-level, not hardware-driver-specific; the dependency list hints the covered surface is bridge/region/manager infrastructure.

## `sources/bpf-next/drivers/fpga/tests/Makefile`
- Purpose: Build rule for FPGA KUnit test objects.
- Important symbols/config: `obj-$(CONFIG_FPGA_KUNIT_TESTS) += fpga-mgr-test.o fpga-bridge-test.o fpga-region-test.o`.
- Dependencies: Tied directly to `CONFIG_FPGA_KUNIT_TESTS`.
- Integration role: Connects the test Kconfig option to compilation of manager, bridge, and region test suites.
- Risks: No per-test granularity; enabling the option builds all three suites together.
- Study notes: The file confirms the current visible test focus is on core framework pieces rather than DFL or vendor-specific manager drivers.
