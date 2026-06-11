## `sources/bpf-next/drivers/edac/edac_module.c`
- Purpose: EDAC core module entry/exit and top-level EDAC sysfs bus registration.
- Important symbols: `EDAC_VERSION`, `edac_set_debug_level()` and `edac_debug_level` under `CONFIG_EDAC_DEBUG`, `edac_op_state_to_string()`, static `edac_subsys`, `edac_init()`, `edac_exit()`.
- Dependencies: EDAC core helpers from `edac_mc.h`/`edac_module.h`, especially `edac_mc_sysfs_init/exit()`, `edac_pci_clear_parity_errors()`, `edac_debugfs_init/exit()`, and workqueue setup/teardown.
- Integration role: creates `/sys/devices/system/edac`, exposes `edac_get_sysfs_subsys()` to other EDAC files, then initializes sysfs/debugfs/workqueue in a defined order via `subsys_initcall()`.
- Risks: init unwinding is manual and order-sensitive; the `FIXME` notes PCI parity clearing only covers devices present at module init, not later hotplugged devices.
- Study notes: `edac_op_state_to_string()` is a small but central diagnostic helper used by lower drivers when logging controller mode.

## `sources/bpf-next/drivers/edac/edac_module.h`
- Purpose: private EDAC core header aggregating internal subsystem APIs and config-dependent wrappers.
- Important symbols: prototypes for MC sysfs, EDAC device sysfs, workqueue control, debugfs helpers, PCI parity/sysfs helpers; debugfs wrappers become inline no-ops when `CONFIG_EDAC_DEBUG` is off.
- Dependencies: includes `acpi/ghes.h`, `edac_mc.h`, `edac_pci.h`, `edac_device.h`; this is the internal glue header shared across EDAC drivers.
- Integration role: normalizes cross-file linkage and hides feature gating (`CONFIG_EDAC_DEBUG`, `CONFIG_PCI`) behind shared declarations/macros.
- Risks: the `#else CONFIG_PCI` path uses empty macros for function-like APIs, so type checking disappears there; callers must tolerate those compile-time elisions.
- Study notes: this file defines the surface area the rest of the EDAC tree relies on; useful starting point for tracing subsystem boundaries.

## `sources/bpf-next/drivers/edac/edac_pci.c`
- Purpose: EDAC PCI controller core implementation: allocation, global registration, polling work, and generic parity controller creation.
- Important symbols: `edac_pci_alloc_ctl_info()`, `edac_pci_add_device()`, `edac_pci_del_device()`, `edac_pci_workq_function()`, `edac_pci_create_generic_ctl()`, global `edac_pci_list`, `edac_pci_ctls_mutex`, `pci_indexes`.
- Dependencies: sysfs hooks from `edac_pci_sysfs.c`, workqueue helpers from `edac_module.h`, global op-state constants from EDAC core.
- Integration role: maintains the global list of registered PCI EDAC controllers, sets up poll-vs-interrupt mode, and provides the generic parity checker used by chipset drivers that want PCI parity monitoring.
- Risks: `edac_pci_free_ctl_info()` only calls `edac_pci_remove_sysfs()` and relies on kobject release to free memory; misuse outside the expected lifecycle could leak or double-remove. Generic controller indexing uses a plain static `edac_pci_idx`, unlike `edac_pci_alloc_index()` which is atomic.
- Study notes: list removal uses RCU plus `synchronize_rcu()` because NMI-side traversals are expected elsewhere; that choice explains the otherwise heavy removal path.

## `sources/bpf-next/drivers/edac/edac_pci.h`
- Purpose: public PCI-side EDAC definitions, controller structure, helper register writers, and exported API declarations.
- Important symbols: `struct edac_pci_ctl_info`, `struct edac_pci_counter`, `to_edac_pci_ctl_work()`, inline `pci_write_bits8/16/32()`, controller lifecycle APIs.
- Dependencies: Linux PCI/device/kobject/workqueue headers and `linux/edac.h`; contents are only active under `CONFIG_PCI`.
- Integration role: defines the object that `edac_pci.c` and PCI-aware chipset drivers exchange, including sysfs kobject storage and poll worker state.
- Risks: `name` buffer sizing depends on `EDAC_DEVICE_NAME_LEN`; callers of `edac_pci_alloc_ctl_info()` pass an arbitrary name string, so overly long names depend on the allocator-side `snprintf()` behavior.
- Study notes: the bit-masked PCI config writers are reused by older chipset drivers to clear status bits without clobbering unrelated fields.

## `sources/bpf-next/drivers/edac/edac_pci_sysfs.c`
- Purpose: sysfs frontend and parity-scanning implementation for EDAC PCI support.
- Important symbols: module params `check_pci_errors` and `edac_pci_panic_on_pe`; per-instance sysfs via `edac_pci_create_instance_kobj()`; top-level `/sys/.../edac/pci` setup in `edac_pci_main_kobj_setup()`; parity routines `edac_pci_do_parity_check()`, `edac_pci_clear_parity_errors()`, `edac_pci_handle_pe()`, `edac_pci_handle_npe()`.
- Dependencies: EDAC core sysfs root from `edac_get_sysfs_subsys()`, PCI iteration APIs, and `edac_pci_ctl_info` from `edac_pci.h`.
- Integration role: exposes global EDAC PCI policy/counters in sysfs, exposes per-controller counters, and implements the actual PCI config-space parity/status scan used by generic or event-driven PCI EDAC paths.
- Risks: sysfs integer stores use `isdigit(*buffer)` plus `simple_strtoul()`, which is permissive and ignores malformed trailing input. Global counters `pci_parity_count`/`pci_nonparity_count` are `atomic_t`, but sysfs attributes `pci_parity_count`/`pci_nonparity_count` are wired through `edac_pci_int_show()` as if they were plain `int *`, which is type-fragile.
- Study notes: the kobject lifetime model is two-level: instance kobjects hold refs on the main `pci` kobject, and the main kobject holds a module ref until the last instance disappears.

## `sources/bpf-next/drivers/edac/fsl_ddr_edac.c`
- Purpose: Freescale/NXP DDR memory-controller EDAC driver for several PowerPC and Layerscape/i.MX9 SoCs.
- Important symbols: MMIO access helpers `ddr_reg_addr()`, `ddr_in32()`, `ddr_out32()`, ECC helpers `calculate_ecc()`, `syndrome_from_bit()`, `sbe_ecc_decode()`, core handlers `fsl_mc_check()`, `fsl_mc_err_probe()`, `fsl_mc_err_remove()`.
- Dependencies: platform/of resource APIs, EDAC MC core, register constants in `fsl_ddr_edac.h`, optional debug sysfs attributes under `CONFIG_EDAC_DEBUG`.
- Integration role: maps controller registers, detects ECC enablement, populates `mem_ctl_info`, registers either polling (`mci->edac_check`) or interrupt-based handling, and reports ECC events via `edac_mc_handle_error()`.
- Risks: row lookup is a linear scan across `mci->nr_csrows`; out-of-range PFNs are logged but still passed to EDAC with the computed `row_index`. The code explicitly lacks 32-bit bus-width SBE decode support.
- Study notes: `TYPE_IMX9` changes register addressing substantially by splitting inject/error blocks, so `ddr_reg_addr()` is the key abstraction to understand first.

## `sources/bpf-next/drivers/edac/fsl_ddr_edac.h`
- Purpose: register map, bit definitions, platform flags, and private data for the Freescale DDR EDAC driver.
- Important symbols: controller offsets like `FSL_MC_ERR_DETECT`, `FSL_MC_ERR_DISABLE`, `FSL_MC_ERR_SBE`; config bits like `DSC_ECC_EN`, `DDR_EDE_SBE`, `DDR_EDE_MBE`; `TYPE_IMX9`; `struct fsl_mc_pdata`.
- Dependencies: EDAC logging macro `fsl_mc_printk()` wraps `edac_mc_chipset_printk()`.
- Integration role: central ABI for `fsl_ddr_edac.c`, especially MMIO layout, error bit decoding, and saved controller state across probe/remove.
- Risks: this header hardcodes SoC-specific register offsets; correctness depends entirely on the `flag`-based address remapping in the `.c` file.
- Study notes: `orig_ddr_err_disable` and `orig_ddr_err_sbe` in `struct fsl_mc_pdata` explain how probe/remove preserve firmware-programmed controller state.

## `sources/bpf-next/drivers/edac/ghes_edac.c`
- Purpose: bridge ACPI APEI/GHES memory error reports into the EDAC memory-controller reporting path.
- Important symbols: `struct ghes_pvt`, global `ghes_pvt` protected by `ghes_lock`, DMI-derived `ghes_hw`, DIMM enumeration via `enumerate_dimms()`/`assign_dmi_dimm_info()`, notifier callback `ghes_edac_report_mem_error()`, registration functions `ghes_edac_register()`/`ghes_edac_unregister()`.
- Dependencies: ACPI GHES, DMI/SMBIOS helpers, CPER memory error helpers (`cper_mem_err_*`), EDAC raw error interface (`edac_raw_mc_handle_error()`).
- Integration role: synthesizes a single logical `mem_ctl_info` from SMBIOS DIMM inventory, then translates asynchronous firmware-reported CPER memory sections into EDAC error descriptors with labels/location text.
- Risks: only one global logical controller is supported; multiple GHES devices share refcounted registration rather than distinct MCs. Error handling uses shared fixed-size buffers (`msg[80]`, `other_detail[400]`) guarded by a spinlock, so truncation is expected for verbose firmware detail.
- Study notes: when SMBIOS is missing, the driver creates a fake one-DIMM topology and warns loudly; that fallback is visible behavior, not just an internal shortcut.

## `sources/bpf-next/drivers/edac/highbank_l2_edac.c`
- Purpose: EDAC device driver for Calxeda Highbank L2 cache ECC interrupts.
- Important symbols: `struct hb_l2_drvdata`, IRQ handler `highbank_l2_err_handler()`, OF match table `hb_l2_err_of_match`, probe/remove functions.
- Dependencies: platform resources, OF matching, EDAC device core (`edac_device_alloc_ctl_info()`, `edac_device_handle_ce/ue()`).
- Integration role: maps a small register block, clears single-/double-bit interrupt status, and reports CE/UE events as EDAC device errors rather than MC errors.
- Risks: probe opens a devres group after allocating `dci`, but on `devres_open_group()` failure it returns immediately without freeing `dci`. IRQ handler uses two independent `if` blocks, which is correct but means a shared interrupt that aliases both lines would report both events in one call.
- Study notes: this is one of the smallest EDAC integrations in the set; useful as a reference for the `edac_device_*` path instead of `edac_mc_*`.

## `sources/bpf-next/drivers/edac/highbank_mc_edac.c`
- Purpose: EDAC memory-controller driver for Calxeda Highbank/ECX-2000 DDR ECC hardware.
- Important symbols: register offsets for error and interrupt blocks, `struct hb_mc_drvdata`, IRQ handler `highbank_mc_err_handler()`, injection support via `highbank_mc_err_inject()` and `inject_ctrl` sysfs attribute, settings tables `hb_settings`/`mw_settings`.
- Dependencies: platform/OF APIs, EDAC MC core, selected per-compatible offsets via `of_device_id.data`.
- Integration role: maps controller MMIO, validates ECC enablement, exposes a single-DIMM logical topology, registers IRQ-based reporting, and optionally permits syndrome injection through a device attribute.
- Risks: DIMM geometry is intentionally synthetic (“Only a single 4GB DIMM is supported” in code), so reported topology is simplified. Error address decoding reports only row/channel `0`, without richer topology mapping.
- Study notes: the compatible-specific `err_offset`/`int_offset` abstraction is the main difference between Highbank and ECX-2000 handling.

## `sources/bpf-next/drivers/edac/i10nm_base.c`
- Purpose: Intel 10nm server EDAC backend for Icelake Xeon D/X, Sapphire/Emerald Rapids, and Granite Rapids class CPUs, including optional HBM and retry-read-error-log support.
- Important symbols: many PCI/MMIO accessor macros; per-platform `res_config` instances (`i10nm_cfg0`, `i10nm_cfg1`, `spr_cfg`, `gnr_cfg`); retry-read-error-log tables `*_reg_rrl_*`; decode path `i10nm_mc_decode_available()`/`i10nm_mc_decode()`; MMIO discovery via `i10nm_get_imc_num()`, `i10nm_get_ddr_munits()`, `i10nm_get_hbm_munits()`; module params `decoding_via_mca`, `retry_rd_err_log`.
- Dependencies: `skx_common.h` infrastructure for shared Intel server EDAC plumbing, x86 CPU ID matching, MCA/MCE interfaces, PCI config space discovery, EDAC core.
- Integration role: discovers per-socket IMCs, maps IMC MMIO, registers one `mem_ctl_info` per present IMC, hooks MCE decode callbacks, and optionally reads/controls retry-read-error-log registers for extra context.
- Risks: this file is highly stateful and platform-conditional; global `res_cfg`, `i10nm_edac_list`, `mem_cfg_2lm`, and module params drive many branches. Resource discovery failures often abort the whole driver after partial setup, relying on `skx_remove()` to clean up. MCA decode is explicitly disabled for 2LM and DDRT cases.
- Study notes: the Granite Rapids path is special: runtime-discovered DDR IMC count can rewrite `cfg->ddr_imc_num`, then fully rebuild the socket/bus mapping. That is a key control-flow quirk.

## `sources/bpf-next/drivers/edac/i3000_edac.c`
- Purpose: EDAC driver for Intel 3000/3010 memory hub controllers.
- Important symbols: MMIO/PCI register definitions around `MCHBAR`, `ERRSTS`, `DEAP/EDEAP`; helpers `deap_pfn()`, `deap_offset()`, `deap_channel()`; error capture `i3000_get_error_info()` and reporting `i3000_process_error_info()`; topology discovery `i3000_is_interleaved()` and `i3000_probe1()`.
- Dependencies: PCI config/MMIO access, EDAC MC core, generic PCI parity EDAC via `edac_pci_create_generic_ctl()`.
- Integration role: maps MCHBAR MMIO to derive rank boundaries and channel interleave mode, polls ECC error registers, reports CE/UE with PFN/channel info, and optionally enables generic PCI parity monitoring alongside MC reporting.
- Risks: error register sampling is explicitly racy; the code handles CE-overwritten-by-UE but still may lose detail. Manual fallback initialization in `i3000_init()` duplicates probe logic when normal PCI driver binding did not populate `mci_pdev`.
- Study notes: `edac_op_state` is exposed as a module param here, unlike newer drivers that rely on central core config only.

## `sources/bpf-next/drivers/edac/i3200_edac.c`
- Purpose: EDAC driver for Intel 3200/3210 memory hub controllers.
- Important symbols: 64-bit `MCHBAR` handling, `how_many_channels()`, ECC log helpers `eccerrlog_syndrome()`/`eccerrlog_row()`, error flow `i3200_get_and_clear_error_info()` and `i3200_process_error_info()`, DRB helpers `i3200_get_drbs()`/`drb_to_nr_pages()`.
- Dependencies: PCI config, MMIO via `ioremap()`, EDAC MC core, `io-64-nonatomic-lo-hi.h` for `readq()` support on split architectures.
- Integration role: discovers single vs dual channel mode, reads per-channel DRB/ECCERRLOG MMIO state, registers a polling EDAC MC, and reports CE/UE events.
- Risks: reported error strings still say `"i3000 UE"`/`"i3000 CE"` inside `i3200_process_error_info()`, which looks like a copy/paste bug in diagnostics. As with `i3000`, the double-read error snapshot handles one hardware race but not all loss scenarios.
- Study notes: the “stacked” memory layout detection (`i3200_is_stacked()`) affects how second-channel DRB deltas are interpreted; that logic is central to capacity reporting.

## `sources/bpf-next/drivers/edac/i5000_edac.c`
- Purpose: EDAC driver for Intel 5000-class FB-DIMM memory controllers.
- Important symbols: very large register/bit taxonomy for fatal/nonfatal FB-DIMM errors; private device bundle `struct i5000_pvt`; error handlers `i5000_process_fatal_error_info()` and `i5000_process_nonfatal_error_info()`; DIMM sizing via `calculate_dimm_size()`/`i5000_init_csrows()`.
- Dependencies: multiple PCI functions/devices for system address, branch map/errors, FSB error regs, and branch devices; EDAC MC core plus generic PCI parity EDAC.
- Integration role: gathers data across several chipset PCI functions, derives DIMM geometry from MTR/AMB-present registers, enables controller error reporting, and classifies many Intel-specific error types into EDAC fatal/corrected/uncorrected events.
- Risks: topology mapping is nontrivial and uses an auxiliary `dimm_info[MAX_CSROWS][MAX_CHANNELS]` matrix rather than directly populating EDAC layers, which the file itself labels as awkward. Some “misc” nonfatal conditions are optionally logged as corrected errors via `misc_messages`.
- Study notes: channel/branch/rank decoding differs between fatal, nonfatal UE, and CE paths; the code uses different log registers/macros for each, so tracing one path at a time is easier.

## `sources/bpf-next/drivers/edac/i5100_edac.c`
- Purpose: EDAC driver for Intel 5100 memory controllers, including scrubbing maintenance and debugfs-backed error injection.
- Important symbols: controller/status/error register helpers, `struct i5100_priv`, chip-select/DIMM mapping helpers `i5100_rank_to_slot()` and `i5100_init_dimm_csmap()`, log readers `i5100_read_log()`/`i5100_check_error()`, scrub control `i5100_refresh_scrubbing()`/`i5100_set_scrub_rate()`, injection support `i5100_do_inject()` and debugfs setup.
- Dependencies: multiple PCI devices/functions (MC, channel MMIO, injection), delayed work, debugfs helpers from EDAC core, SPD reads via chipset-specific command/status registers.
- Integration role: builds an EDAC MC over two independent channels, infers DIMM rank counts from SPD, maintains one-shot hardware scrubbing as periodic software refresh, reports recoverable/unrecoverable events, and exposes low-level injection knobs in debugfs.
- Risks: DIMM-to-chip-select mapping is heuristic and explicitly “not the only way” according to comments. SPD reads are polled with short busy waits and can fail silently into zero-rank slots. Error injection relies on undocumented/experimental device 19 behavior.
- Study notes: this file mixes reporting, topology discovery, scrubbing policy, and injection; `struct i5100_priv` is the best map of those responsibilities.

## `sources/bpf-next/drivers/edac/i5400_edac.c`
- Purpose: EDAC driver for Intel 5400 (Seaburg) FB-DIMM memory controllers.
- Important symbols: error mask taxonomy (`EMASK_M*`, `ERROR_*` groups), device bundle `struct i5400_pvt`, error readers `i5400_get_error_info()`, nonrecoverable path `i5400_proccess_non_recoverable_info()`, nonfatal path `i5400_process_nonfatal_error_info()`, DIMM sizing via `calculate_dimm_size()` and `i5400_init_dimms()`.
- Dependencies: multiple chipset PCI functions/devices, EDAC MC core, generic PCI parity EDAC.
- Integration role: similar architectural role to `i5000_edac.c`, but adapted to 5400-specific register layouts and error taxonomy; builds a 3-layer EDAC topology of branch/channel/slot DIMMs and reports Intel FB-DIMM events.
- Risks: naming and register reuse are messy, with comments calling out differences from i5000 and even a misspelled function name (`proccess`). The driver assumes fixed maximum geometry (`MAX_BRANCHES`, `CHANNELS_PER_BRANCH`, `DIMMS_PER_CHANNEL`) and then filters actual presence via MTR/AMB-present bits.
- Study notes: the 5400 driver is structurally close to i5000 but not identical; comments explicitly warn that some log fields changed registers, so direct copy assumptions are unsafe.
