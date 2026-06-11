## `sources/bpf-next/drivers/edac/mem_repair.c`
- Purpose: generic EDAC “memory repair” sysfs frontend. It builds per-instance attribute groups (`mem_repair0`, `mem_repair1`, …) and routes reads/writes to driver-provided `edac_mem_repair_ops`.
- Important symbols: `enum edac_mem_repair_attributes` defines the sysfs surface; `edac_repair_type[]` is exported for shared repair-type strings; `MR_ATTR_SHOW`, `MR_ATTR_STORE`, and `MR_DO_OP` generate the sysfs handlers; `mem_repair_attr_visible()` hides unsupported attributes or downgrades RW attributes to RO if only getters exist.
- Dependencies: relies on `struct edac_dev_feat_ctx`, `ctx->mem_repair[inst]`, and callback table `struct edac_mem_repair_ops` from `linux/edac.h`. Uses devres allocation and sysfs helpers.
- Integration role: `edac_mem_repair_get_desc()` is the entry point for client drivers to obtain an attribute group descriptor for one repair instance.
- Risks: no visible bounds check on `instance` vs `ctx->mem_repair[]`; all callbacks are assumed valid once visibility exposes an attribute; `sprintf()` into `name` is safe only if `EDAC_FEAT_NAME_LEN` is large enough.
- Study notes: this is a generic abstraction layer, not a hardware driver; behavior is almost entirely determined by the supplied ops table.

## `sources/bpf-next/drivers/edac/mpc85xx_edac.c`
- Purpose: Freescale MPC85xx EDAC driver umbrella. It covers PCI/PCIe controller errors, L2 cache ECC errors, and delegates DRAM controller support to `fsl_mc_err_probe/remove`.
- Important symbols/config:
  - `edac_op_state` selects poll vs interrupt mode and is normalized in probe/init.
  - PCI path (`CONFIG_PCI`): `mpc85xx_pci_check()`, `mpc85xx_pcie_check()`, `mpc85xx_pci_isr()`, `mpc85xx_pci_err_probe()`.
  - L2 path: sysfs injection attributes (`inject_data_hi/lo`, `inject_ctrl`), `mpc85xx_l2_check()`, `mpc85xx_l2_isr()`, `mpc85xx_l2_err_probe()`.
  - Driver tables: OF matches for L2 and memory controller, plus `drivers[]` registered by `platform_register_drivers()`.
- Dependencies: platform bus, OF resource/IRQ lookup, EDAC core (`edac_pci_*`, `edac_device_*`), big-endian MMIO helpers, and external Freescale DDR EDAC support via `fsl_ddr_edac.h`.
- Integration role: registers multiple platform drivers from one module; L2 and PCI errors become EDAC events, while memory-controller handling is deferred to another implementation.
- Risks:
  - `orig_pci_err_cap_dr`, `orig_pci_err_en`, and `orig_l2_err_disable` are global, so multiple devices would share saved register state.
  - L2 injection sysfs uses `isdigit(*data)` + `simple_strtoul()`, which is permissive and legacy.
  - Probe paths adjust resources by fixed `0xe00` offsets, so correctness depends on hardware register layout matching assumptions.
- Study notes: the file mixes three subdrivers; when reading it, separate PCI, L2, and MC flows first.

## `sources/bpf-next/drivers/edac/mpc85xx_edac.h`
- Purpose: hardware definition header for the MPC85xx EDAC driver.
- Important symbols: module strings (`MPC85XX_REVISION`, `EDAC_MOD_STR`), L2 register offsets and bit masks, PCI/PCIe error register offsets and masks, and the per-device private-data structs `mpc85xx_l2_pdata` and `mpc85xx_pci_pdata`.
- Dependencies: consumed by `mpc85xx_edac.c`; assumes EDAC printk helpers and kernel integer types.
- Integration role: centralizes register map/bitfield knowledge so probe/check code can stay readable.
- Risks: raw numeric offsets/masks are architecture-specific and easy to misuse if reused across SoC variants without validation.
- Study notes: this header carries the ABI between the C driver and the controller register layout.

## `sources/bpf-next/drivers/edac/npcm_edac.c`
- Purpose: Nuvoton NPCM memory-controller EDAC driver for NPCM7xx and NPCM8xx, handling ECC interrupts and optional debugfs-based error injection.
- Important symbols/config:
  - `struct npcm_platform_data` parameterizes register offsets, masks, and shifts per chip family.
  - `handle_ce()` / `handle_ue()` decode address, data, source ID, syndrome and report via `edac_mc_handle_error()`.
  - `edac_ecc_isr()` checks CE first, then UE, and acknowledges via regmap writes.
  - Debug path: `setup_debugfs()` and `force_ecc_error()` allow syndrome injection on NPCM8xx when `CONFIG_EDAC_DEBUG` is enabled.
  - Probe sets `mtype_cap = MEM_FLAG_DDR4`, `EDAC_FLAG_SECDED`, hardware scrub support, and forces interrupt mode.
- Dependencies: platform/OF matching, `regmap`, EDAC core, debugfs, and polling helper `regmap_read_poll_timeout()`.
- Integration role: one platform driver with per-compatible platform data (`npcm750_edac`, `npcm845_edac`), registering a single `mem_ctl_info`.
- Risks:
  - `npcm_regmap` is a file-global pointer, so concurrent multiple-controller support would be fragile.
  - `edac_remove()` disables ECC (`regmap_update_bits(...ecc_en_mask, 0)`), which is a strong teardown side effect.
  - `edac_ecc_isr()` handles only one of CE/UE per interrupt because of `if/else if`.
- Study notes: the platform-data table is the core abstraction; understanding chip differences mostly means comparing those register definitions.

## `sources/bpf-next/drivers/edac/octeon_edac-l2c.c`
- Purpose: Cavium Octeon L2 cache EDAC driver, polling hardware error CSRs and reporting corrected/uncorrected tag/data errors.
- Important symbols:
  - OCTEON1 path: `octeon_l2c_poll_oct1()` reads `CVMX_L2T_ERR` and `CVMX_L2D_ERR`.
  - OCTEON2 path: `_octeon_l2c_poll_oct2()` / `octeon_l2c_poll_oct2()` read per-TAD `CVMX_L2C_ERR_TDTX()` and `CVMX_L2C_ERR_TTGX()`.
  - `octeon_l2c_probe()` selects handler based on `OCTEON_IS_OCTEON1PLUS()` and allocates an `edac_device_ctl_info` with blocks “Tags” and “Data”.
- Dependencies: Octeon CSR access (`cvmx_read_csr/cvmx_write_csr`), platform bus, and EDAC device API.
- Integration role: a polling-only platform EDAC device named `octeon_l2c_edac`.
- Risks:
  - In probe, the OCTEON1 setup writes `l2d_err.u64` back to `CVMX_L2T_ERR`, which looks suspicious because it likely intended `CVMX_L2D_ERR`.
  - No interrupt mode; error detection latency depends on EDAC polling cadence.
- Study notes: split logic by silicon generation first; the data/tag block index passed to EDAC (`0` vs `1`) matters for event attribution.

## `sources/bpf-next/drivers/edac/octeon_edac-lmc.c`
- Purpose: Octeon DRAM memory-controller EDAC driver with polling-based ECC reporting and sysfs-assisted software injection for OCTEON II.
- Important symbols/config:
  - Private state `struct octeon_lmc_pvt` stores synthetic injection parameters.
  - `octeon_lmc_edac_poll()` handles OCTEON1 using `CVMX_LMCX_MEM_CFG0`.
  - `octeon_lmc_edac_poll_o2()` handles OCTEON II using `CVMX_LMCX_INT`, optionally fabricating `FADR` fields from sysfs injection state.
  - `TEMPLATE_SHOW/STORE` macros generate sysfs controls for `inject`, `dimm`, `rank`, `bank`, `row`, `col`; `error_type` uses string values `single`/`double`.
  - Probe disables hardware interrupt enable bits and registers the MC with `octeon_dev_groups`.
- Dependencies: Octeon CSR headers, EDAC MC core, platform driver framework.
- Integration role: platform driver `octeon_lmc_edac` for per-controller memory error reporting, with sysfs knobs primarily for exercising decode/reporting paths.
- Risks:
  - Sysfs parsers accept only inputs starting with a digit in template stores; invalid input returns `0` rather than `-EINVAL`.
  - Injection is software-simulated in polling logic rather than hardware-triggered.
  - Probe for OCTEON II reads/writes `CVMX_LMCX_MEM_CFG0` into a `cvmx_lmcx_int_en` union, which is easy to misread and worth checking against hardware docs.
- Study notes: the sysfs injection path is tightly coupled to the poller, not a generic EDAC injection framework.

## `sources/bpf-next/drivers/edac/octeon_edac-pc.c`
- Purpose: EDAC wrapper for Octeon primary cache errors (I-cache/D-cache) delivered via a notifier rather than direct polling/MMIO.
- Important symbols:
  - `struct co_cache_error` binds a notifier to an `edac_device_ctl_info`.
  - `co_cache_error_event()` reads CP0 cache-error registers, logs details, and maps I-cache errors to CE and D-cache errors to CE/UE depending on the event severity.
  - Probe allocates a CPU/cache EDAC device sized for `num_possible_cpus()` and registers with external notifier hooks.
- Dependencies: external Octeon notifier APIs (`register_co_cache_error_notifier`), CP0 helper functions, per-CPU cached error array `cache_err_dcache[]`, and EDAC device core.
- Integration role: platform driver `octeon_pc_edac`; it turns architecture-specific cache exception notifications into EDAC events.
- Risks: semantics depend on external notifier/event conventions; CE vs UE classification for D-cache errors is event-driven rather than decoded from the register bits alone.
- Study notes: this file is mostly glue code around a notifier interface.

## `sources/bpf-next/drivers/edac/octeon_edac-pci.c`
- Purpose: polling EDAC driver for Octeon PCI controller status/error bits.
- Important symbols:
  - `octeon_pci_poll()` reads `CVMX_NPI_PCI_CFG01`, reports parity and non-parity errors through EDAC PCI helpers, and clears each sticky bit after reporting.
  - `octeon_pci_probe()` allocates/registers `edac_pci_ctl_info` and assigns the poll handler.
- Dependencies: Octeon NPI/PCI register accessors, EDAC PCI core, platform driver.
- Integration role: lightweight platform EDAC device named `octeon_pci_edac`.
- Risks: poll-only, no interrupt path; the probe error path returns `res` initialized to `0`, so failure after allocation can return success-like status if `edac_pci_add_device()` fails.
- Study notes: this is a minimal wrapper over one config register.

## `sources/bpf-next/drivers/edac/pasemi_edac.c`
- Purpose: PCI-based EDAC driver for PA Semi PWRficient on-chip memory controllers.
- Important symbols/config:
  - Register definitions cover controller enable, ECC control, scrub, error status/log, and rank configuration.
  - `pasemi_edac_get_error_info()` reads/acks status and clears SBE overflow.
  - `pasemi_edac_process_error_info()` maps hardware status to EDAC corrected/uncorrected events using `MCDEBUG_ERRLOG1A` chip-select info.
  - `pasemi_edac_init_csrows()` derives per-rank DIMM size from `MCDRAM_RANKCFG`.
  - Probe enables relevant logging/detection bits, builds two EDAC layers (chip-select and channel), sets scrub capabilities, clears stale status, then registers the controller.
- Dependencies: PCI config-space access, EDAC MC core, global `edac_op_state` via `opstate_init()`.
- Integration role: classic PCI EDAC memory-controller driver keyed by vendor/device ID.
- Risks:
  - `last_page_in_mmc` and `system_mmc_id` are global across devices and accumulate state.
  - Error reporting uses `mci->csrows[cs]`, reflecting older EDAC internals and making assumptions about valid `cs`.
  - Probe sets up controller policy bits but does not restore them on remove.
- Study notes: this driver is compact; the main logic is “read status -> decode chip-select -> report EDAC event”.

## `sources/bpf-next/drivers/edac/pnd2_edac.c`
- Purpose: Intel Pondicherry2 EDAC driver for Apollo Lake and Denverton. It is primarily an address-decoder plus MCE consumer: it turns system addresses from machine checks into channel/DIMM/rank/bank/row/column reports.
- Important symbols/config:
  - `struct dunit_ops` abstracts per-platform register access, ECC checks, DIMM discovery, region construction, and PMI-to-memory translation. `apl_ops` and `dnv_ops` are selected by CPU ID.
  - Global region/interleave state (`mot`, `as0/as1/as2`, `top_lm/top_hm`, selectors, hash masks) is built once by `get_registers()`.
  - Register access differs sharply by platform: APL uses hidden P2SB mailbox reads (`apl_rd_reg()`), DNV uses PCI/MMIO (`dnv_rd_reg()`).
  - First-stage decode: `sys2pmi()` removes MMIO gaps, applies symmetric/asymmetric/MOT interleave rules, and chooses PMI address/index.
  - Second-stage decode: `apl_pmi2mem()` uses `dimms[]` geometry tables plus optional bank/rank hashing; `dnv_pmi2mem()` reconstructs row/bank/column from hardware mapping registers.
  - Error path: `pnd2_mce_check_error()` filters MCEs, `pnd2_mce_output_error()` decodes address and reports through `edac_mc_handle_error()`.
  - Debug path (`CONFIG_EDAC_DEBUG`): write an address to debugfs to exercise decode logic without a real MCE.
- Dependencies: x86 CPU matching, P2SB sideband access, PCI/MMIO register reads, MCE notifier chain, EDAC MC core, debugfs, and `pnd2_edac.h` bitfield structs.
- Integration role: one EDAC memory controller registered only when GHES/hypervisor ownership checks allow it; it consumes machine-check events rather than polling the controller.
- Risks:
  - Heavy use of file-global mutable decode state (`ops`, region structs, masks, `pnd2_mci`) means the design assumes a single controller instance.
  - Address decode is complex and fragile; small mistakes in register interpretation or hash-bit removal can misidentify DIMMs.
  - APL mailbox code temporarily unhides the P2SB device; failures around busy/status handling are hardware-sensitive.
- Study notes: read it in layers: platform register fetch, region construction, `sys2pmi()`, per-platform `pmi2mem()`, then MCE integration.

## `sources/bpf-next/drivers/edac/pnd2_edac.h`
- Purpose: register-layout/bitfield header for the Pondicherry2 driver.
- Important symbols: packed bitfield structs for bridge registers (`b_cr_*`) and d-unit registers (`d_cr_*`), plus per-register port/offset/read-opcode macros used by `RD_REG`/`RD_REGP`.
- Dependencies: consumed directly by `pnd2_edac.c`; assumes 32-bit register layout matches C bitfield ordering on target builds.
- Integration role: defines the hardware schema that the driver uses for static register snapshots and decode decisions.
- Risks: C bitfields for hardware registers are layout-sensitive and harder to audit than mask/shift helpers; incorrect compiler/ABI assumptions would break decode logic.
- Study notes: this file is the vocabulary for the address-decoder; many “magic” fields in `pnd2_edac.c` come from these structs.

## `sources/bpf-next/drivers/edac/qcom_edac.c`
- Purpose: Qualcomm LLCC EDAC driver for Tag RAM and Data RAM ECC errors in the LLC controller.
- Important symbols/config:
  - Error classes are enumerated as `LLCC_DRAM_CE/UE` and `LLCC_TRAM_CE/UE`.
  - `edac_reg_data[]` describes syndrome-register counts and count/way masks per error class.
  - `qcom_llcc_core_setup()` programs LLCC interrupt propagation and single-bit error threshold.
  - `dump_syn_reg_values()` reads syndrome/count/way registers from a bank and then clears interrupt/counter status.
  - `llcc_ecc_irq_handler()` scans all banks for DRP/TRP CE/UE bits and emits EDAC device events.
  - Probe prefers IRQ mode if `ecc_irq` is provided by the LLCC driver; otherwise it falls back to polling every 5 seconds.
- Dependencies: platform data supplied by the LLCC driver (`struct llcc_drv_data` with regmaps and offsets), `regmap`, EDAC device core, and LLCC-specific headers.
- Integration role: secondary platform driver layered on top of the LLCC core driver; `pdev->dev.platform_data` is the interface boundary.
- Risks:
  - Tight coupling to LLCC-provided platform data; no local validation of structure ownership/versioning.
  - Bank scan logic treats CE and UE with `if/else if`, so only one DRP and one TRP class per bank are handled per pass.
  - `edac_device_del_device(edev_ctl->dev)` in remove relies on the stored `dev` pointer; correct, but easy to misread.
- Study notes: most hardware knowledge is abstracted behind `llcc_edac_reg_offset`; the driver is primarily orchestration and reporting.

## `sources/bpf-next/drivers/edac/sb_edac.c`
- Purpose: large Intel server-memory EDAC driver supporting Sandy Bridge, Ivy Bridge, Haswell, Broadwell, and Knights Landing. It discovers memory-controller PCI functions, builds DIMM topology, decodes MCE addresses into memory locations, and reports EDAC events.
- Important symbols/config:
  - Core abstractions: `struct sbridge_info` holds per-CPU-family callbacks/tables; `struct sbridge_pvt` carries discovered PCI devices, DIMM geometry, and mirroring/lockstep state; `struct sbridge_dev` groups PCI devices per IMC/socket.
  - CPU-family support is selected through `sbridge_cpuids[]` and family-specific PCI-device tables/binders (`*_mci_bind_devs()`).
  - Topology discovery:
    - `get_dimm_config()` / `__populate_dimms()` read MTR/MCMTR/RAS state and fill `dimm_info`.
    - `get_memory_layout()` walks SAD/TAD/RIR tables and logs the address-routing layout.
    - KNL has a special `knl_get_dimm_capacity()` path because DIMM sizes are inferred indirectly.
  - Error decode:
    - `sbridge_mce_check_error()` filters usable memory MCEs.
    - `sbridge_mce_output_error()` classifies severity and invokes address decoding.
    - `get_memory_error_data()` walks SAD -> TAD -> RIR to find socket/HA/channel/rank and some DDR4 row/column details.
  - Module lifecycle: `sbridge_get_all_devices()` acquires all required PCI devices, `sbridge_register_mci()` registers one `mem_ctl_info` per IMC, and MCE decode chain registration happens after successful probe.
- Dependencies: x86 CPU-ID matching, MCE notifier chain, PCI config-space reads across many devices/functions, EDAC MC core, GHES ownership checks, and platform-specific address-decoder knowledge baked into register tables/macros.
- Integration role: this is both hardware-discovery code and runtime error-decoder for Intel server IMCs; other subsystems feed it MCEs, and it feeds EDAC.
- Risks:
  - Very high complexity and extensive file-global state (`sbridge_edac_list`, shared buffers `sb_msg*`), so concurrency/reentrancy analysis matters.
  - Address decode is architecture- and mode-dependent; mirroring, lockstep, channel hashing, close/open-page modes, and KNL special cases all alter interpretation.
  - Some decode/report paths intentionally fall back to partial information when exact channel/DIMM mapping is impossible.
- Study notes: treat it as three layers: PCI inventory/binding, DIMM/layout discovery, and MCE address decode. KNL is effectively a separate subdriver living in the same file.

## `sources/bpf-next/drivers/edac/scrub.c`
- Purpose: generic EDAC scrub-control sysfs frontend, analogous to `mem_repair.c` but for memory scrubbers.
- Important symbols:
  - `enum edac_scrub_attributes` defines the exported attributes (`addr`, `size`, `enable_background`, cycle durations).
  - `EDAC_SCRUB_ATTR_SHOW/STORE` generate sysfs handlers that dispatch to `struct edac_scrub_ops`.
  - `scrub_attr_visible()` selectively exposes attributes and downgrades RW to RO when setters are absent.
  - `scrub_create_desc()` allocates one per-instance context and publishes group names like `scrub0`.
- Dependencies: `struct edac_dev_feat_ctx`, `ctx->scrub[inst]`, and `struct edac_scrub_ops` from EDAC core headers; devres/sysfs helpers.
- Integration role: `edac_scrub_get_desc()` lets client drivers attach a uniform scrub-control sysfs subtree without hand-writing attributes.
- Risks:
  - Same instance-index trust issue as `mem_repair.c`: visible code does not validate `inst` against array bounds.
  - Temporary local `dev_attr[]` is copied into devres storage, which is correct but important to notice.
- Study notes: this is infrastructure code; actual scrub semantics come from backend ops.

## `sources/bpf-next/drivers/edac/sifive_edac.c`
- Purpose: thin SiFive EDAC adapter that converts SiFive CCACHE ECC notifications into EDAC device events.
- Important symbols:
  - `struct sifive_edac_priv` stores a notifier and the registered EDAC device.
  - `ecc_err_event()` maps `SIFIVE_CCACHE_ERR_TYPE_UE/CE` to `edac_device_handle_ue/ce`.
  - `ecc_register()` allocates the EDAC device, registers it with the core, then subscribes to `register_sifive_ccache_error_notifier()`.
  - Module init creates a synthetic platform device with `platform_device_register_simple()` and binds EDAC state to it.
- Dependencies: SiFive CCACHE notifier API, EDAC device core, platform-device helpers.
- Integration role: there is no hardware probe here; the module instantiates its own platform device solely to anchor the EDAC device and notifier lifecycle.
- Risks:
  - Assumes only one global device instance (`sifive_pdev`).
  - The driver does not inspect any hardware state directly; correctness depends entirely on the notifier source.
- Study notes: this is notifier glue, not a controller driver.
