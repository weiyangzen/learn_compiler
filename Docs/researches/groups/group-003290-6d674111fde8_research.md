## `sources/bpf-next/drivers/soc/mediatek/mtk-svs.c`
- Purpose: MediaTek SVS (Smart Voltage Scaling) platform driver. It calibrates per-bank voltages from efuse/thermal data, programs SVS hardware phases (`INIT01`, `INIT02`, `MON`), and adjusts Linux OPP voltages at runtime.
- Important symbols: `struct svs_platform`, `struct svs_bank`, `struct svs_bank_pdata`; phase/mode enums; register index table `svs_regs_v2`; per-SoC bank tables (`svs_mt8195_banks`, `svs_mt8186_banks`, etc.); voltage helpers like `svs_adjust_pm_opp_volts()`, `svs_set_bank_phase()`, `svs_get_bank_volts_v2/v3()`.
- Dependencies/integration: tightly coupled to `dev_pm_opp`, regulators, runtime PM, thermal zones, NVMEM efuse cells, reset/clock frameworks, IRQ handling, and DT compatibles in `svs_of_match`. Probe path is: SoC-specific `probe()` callback -> efuse reads/parsing -> OPP/bank setup -> IRQ registration -> `svs_start()`.
- Risks: logic is stateful and bank-order dependent; 2-line bank handling updates only part of the OPP table and then resyncs from OPP, so turn-point mistakes propagate. The interrupt-source test in `svs_isr()` is non-obvious because matching `int_st` causes `continue`, so correctness depends on `INTST` semantics not shown here. Error handling falls back to default OPP voltages, which is safe but can mask marginal calibration issues.
- Study notes: MT8183 is materially different: it runs `INIT01`, uses vboot/regulator sequencing, and has custom thermal-efuse parsing. New SoC enablement mainly means adding bank tables, fuse maps, thermal coefficient, and a probe/parsing strategy.

## `sources/bpf-next/drivers/soc/microchip/Kconfig`
- Purpose: build-time menu for Microchip PolarFire SoC support under `drivers/soc/microchip/`.
- Important symbols: `POLARFIRE_SOC_IRQ_MUX`, `POLARFIRE_SOC_SYS_CTRL`, `POLARFIRE_SOC_SYSCONS`.
- Dependencies/integration: `IRQ_MUX` depends on `ARCH_MICROCHIP` and selects `REGMAP`; `SYS_CTRL` depends on mailbox and MTD support; `SYSCONS` selects `MFD_CORE` and is effectively foundational for clocks/resets.
- Study notes: `POLARFIRE_SOC_SYSCONS` defaults to `y`, so syscon/MFD plumbing is treated as core platform infrastructure, while system-controller support is optional and modular.

## `sources/bpf-next/drivers/soc/microchip/Makefile`
- Purpose: object list for the Microchip SoC subtree.
- Important symbols: maps `CONFIG_POLARFIRE_SOC_IRQ_MUX` to `mpfs-irqmux.o`, `CONFIG_POLARFIRE_SOC_SYS_CTRL` to `mpfs-sys-controller.o`, and `CONFIG_POLARFIRE_SOC_SYSCONS` to the two syscon/MFD parent drivers.
- Integration role: mirrors the Kconfig split between IRQ mux, system controller, and syscon parents.
- Study notes: there is no library-style aggregation here; each feature is a standalone platform driver.

## `sources/bpf-next/drivers/soc/microchip/mpfs-control-scb.c`
- Purpose: minimal MFD parent driver for the PolarFire control SCB syscon node.
- Important symbols: `mpfs_control_scb_devs[]` exposes one child cell, `"mpfs-tvs"`.
- Dependencies/integration: matches `microchip,mpfs-control-scb` and calls `devm_mfd_add_devices()` in probe; it relies on generic MFD/syscon infrastructure rather than direct register access.
- Risks/study notes: no private state or error-recovery complexity; this file is mostly DT-to-child-device plumbing.

## `sources/bpf-next/drivers/soc/microchip/mpfs-irqmux.c`
- Purpose: programs the PolarFire SoC GPIO interrupt mux from DT `interrupt-map` data.
- Important symbols: `MPFS_IRQMUX_CR`, direct/non-direct routing bounds, `mpfs_irqmux_is_direct_mode()`, `mpfs_irqmux_probe()`.
- Dependencies/integration: uses the parent syscon’s `regmap`, parses OF interrupt-map entries with `of_imap_parser`, and writes one mux control register.
- Risks: behavior depends on strict DT conventions: `#interrupt-cells = <1>`, `#address-cells = <0>`, valid parent IRQ ranges, and a fully populated interrupt-map. Hardcoded controller/line layout and special casing of controller 1 GPIOs 18-23 make the driver very binding-specific.
- Study notes: the mux model is asymmetrical: many GPIO controller 2 lines need no write because corresponding controller 0/1 lines encode the shared selection bit.

## `sources/bpf-next/drivers/soc/microchip/mpfs-mss-top-sysreg.c`
- Purpose: MFD parent for the MPFS MSS top sysreg block.
- Important symbols: child cell list contains `"mpfs-reset"`.
- Dependencies/integration: matches `microchip,mpfs-mss-top-sysreg`, adds MFD children, then populates DT child platform devices with `devm_of_platform_populate()`.
- Risks/study notes: simple composition driver; ordering matters because child devices are added before DT subnodes are populated.

## `sources/bpf-next/drivers/soc/microchip/mpfs-sys-controller.c`
- Purpose: mailbox-backed system controller service for PolarFire SoC, plus subdevice instantiation for services like RNG/generic-service/auto-update.
- Important symbols: `struct mpfs_sys_controller`, exported APIs `mpfs_blocking_transaction()`, `mpfs_sys_controller_get_flash()`, `mpfs_sys_controller_get()`, and per-compatible subdevice tables.
- Dependencies/integration: depends on mailbox, optional MTD lookup via `microchip,bitstream-flash`, and DT-compatible match data that chooses which static subdevices to register.
- Risks: `transaction_lock` is global, so all controller users serialize across all instances. Failure detection is asymmetric: success is IRQ/completion-driven, while failure becomes timeout plus `resp_status` inspection. Subdevices are registered with `platform_device_register()` from static arrays, but remove only drops the controller ref; explicit subdevice unregister is not present in this file.
- Study notes: the consumer model is refcounted with `kref`; child drivers are expected to call `mpfs_sys_controller_get()` against their parent.

## `sources/bpf-next/drivers/soc/nuvoton/Kconfig`
- Purpose: enables the Nuvoton WPCM450 SoC identification driver.
- Important symbols: `WPCM450_SOC`, which selects `SOC_BUS`.
- Dependencies/integration: defaults to `y` on `ARCH_WPCM450`; this is informational platform support, not a controller driver.
- Study notes: the help text makes clear the driver’s job is SoC model/revision exposure.

## `sources/bpf-next/drivers/soc/nuvoton/Makefile`
- Purpose: builds `wpcm450-soc.o` when `CONFIG_WPCM450_SOC` is enabled.
- Integration role: single-driver subtree.
- Study notes: no split objects or helpers.

## `sources/bpf-next/drivers/soc/nuvoton/wpcm450-soc.c`
- Purpose: early SoC identification for Nuvoton WPCM450 by reading a syscon register and registering a `soc_device`.
- Important symbols: `GCR_PDID`, chip/revision decoding macros, `revisions[]`, `wpcm450_soc_init()`/`wpcm450_soc_exit()`.
- Dependencies/integration: uses `syscon_regmap_lookup_by_compatible("nuvoton,wpcm450-gcr")`, `regmap_read()`, and `soc_device_register()`. It is gated by `of_machine_is_compatible("nuvoton,wpcm450")`.
- Risks: unknown chip IDs or revisions abort registration with `-ENODEV`, so new silicon steppings need table updates. The registered family string is `"Nuvoton NPCM"` while the SoC is WPCM450; that may be intentional lineage naming, but it is worth checking if user-visible output matters.
- Study notes: this is a pure init/exit module, not a platform driver.

## `sources/bpf-next/drivers/soc/pxa/Kconfig`
- Purpose: tiny config surface for legacy PXA SoC support pieces in this directory.
- Important symbols: hidden `PLAT_PXA` marker and `PXA_SSP`.
- Dependencies/integration: `PXA_SSP` is tristate and controls SSP core build.
- Study notes: most platform selection seems handled elsewhere; this file only exposes the SSP block here.

## `sources/bpf-next/drivers/soc/pxa/Makefile`
- Purpose: builds PXA/MMP SoC helper objects.
- Important symbols: `mfp.o` is shared by `CONFIG_PXA3xx` and `CONFIG_ARCH_MMP`; `ssp.o` is controlled by `CONFIG_PXA_SSP`.
- Integration role: `mfp.o` is a shared pinmux support library, while `ssp.o` is a discoverable platform driver.
- Study notes: `mfp.o` is not gated by a dedicated symbol in this directory.

## `sources/bpf-next/drivers/soc/pxa/mfp.c`
- Purpose: core multi-function pin (MFP/MFPR) configuration library for PXA-family SoCs.
- Important symbols: MFPR bit macros, `struct mfp_pin`, global `mfp_table[]`, APIs `mfp_config()`, `mfp_read()`, `mfp_write()`, `mfp_init_base()`, `mfp_init_addr()`, `mfp_config_lpm()`, `mfp_config_run()`.
- Dependencies/integration: depends on external pin encoding/macros from `<linux/soc/pxa/mfp.h>` and on platform code calling `mfp_init_base()` plus `mfp_init_addr()` before use. It writes MMIO directly, protected mostly by `mfp_spin_lock`.
- Risks: initialization order is critical; uninitialized tables or bad address maps will program the wrong registers. `BUG_ON()` is used for invalid pin IDs, so caller mistakes are fatal. Low-power/run reconfiguration helpers iterate without taking the spinlock, so callers must ensure safe context/serialization.
- Study notes: the file separates run-mode and low-power-mode MFPR values explicitly, including special handling when run-mode pull settings would conflict with low-power bits.

## `sources/bpf-next/drivers/soc/pxa/ssp.c`
- Purpose: generic PXA SSP port discovery/ownership layer, exposing request/free APIs used by client drivers.
- Important symbols: global `ssp_list`, exported APIs `pxa_ssp_request()`, `pxa_ssp_request_of()`, `pxa_ssp_free()`, and platform driver `pxa_ssp_driver`.
- Dependencies/integration: uses platform resources, clocks, optional OF matching for SSP type selection, and stores discovered ports in a global list rather than exposing a bus.
- Risks: lifetime is cooperative; clients keep raw `struct ssp_device *` pointers and remove just deletes from the list. OF-probed devices use `of_node` matching, while non-OF devices get numeric `port_id`; callers must use the matching request API.
- Study notes: probe mostly maps resources and records metadata. It does not enable hardware or program registers; this is an ownership/lookup layer for higher-level SSP users.

## `sources/bpf-next/drivers/soc/qcom/Kconfig`
- Purpose: menu of Qualcomm SoC support drivers and helper libraries.
- Important symbols: broad set including `QCOM_AOSS_QMP`, `QCOM_COMMAND_DB`, `QCOM_GENI_SE`, `QCOM_LLCC`, `QCOM_PD_MAPPER`, `QCOM_RPMH`, `QCOM_SMEM`, `QCOM_SPM`, `QCOM_SOCINFO`, `QCOM_APR`, `QCOM_ICC_BWMON`, `QCOM_INLINE_CRYPTO_ENGINE`, `QCOM_UBWC_CONFIG`.
- Dependencies/integration: many entries are helper libraries selected by other drivers (`QCOM_MDT_LOADER`, `QCOM_PDR_MSG`, `QCOM_SMEM_STATE`), while others expose end-user/platform features. Select chains pull in SCM, QMI, AUX bus, debugfs, OF reserved memory, etc.
- Study notes: this menu mixes infrastructure libraries and concrete drivers; reading `Makefile` is necessary to see which configs build single objects versus multi-object composites.

## `sources/bpf-next/drivers/soc/qcom/Makefile`
- Purpose: build map for Qualcomm SoC drivers and helper libraries.
- Important symbols: composite objects like `qcom_rpmh-y := rpmh-rsc.o rpmh.o`, `qmi_helpers-y := qmi_encdec.o qmi_interface.o`, and per-object extra include paths for some files.
- Dependencies/integration: directly mirrors Kconfig, with both standalone platform drivers and internal support libraries built from the same subtree.
- Study notes: `qcom_ice.o` is built from `ice.o`; `QCOM_INLINE_CRYPTO_ENGINE` is library-style support, not a user-visible platform driver only.

## `sources/bpf-next/drivers/soc/qcom/apr.c`
- Purpose: Qualcomm APR/GPR transport core over RPMsg, plus a custom `aprbus` for child service drivers.
- Important symbols: `struct packet_router`, `struct apr_rx_buf`, exported messaging APIs (`apr_send_pkt()`, `gpr_send_pkt()`, `gpr_alloc_port()`), `aprbus`, `apr_add_device()`, PDR integration via `of_apr_add_pd_lookups()` and `apr_pd_status()`.
- Dependencies/integration: depends on RPMsg, OF child nodes describing services, Qualcomm PDR helpers for protection-domain lifecycle, IDR for service/port lookup, and workqueue-based RX dispatch. Probe registers APR/GPR child devices dynamically from DT and PD availability.
- Risks: RX queueing is lock-protected on insertion/removal, but `apr_rxwq()` walks `rx_list` without holding the RX lock during traversal, so concurrent producer interaction deserves scrutiny. Service registration/removal is DT/PDR-driven and dynamic; client drivers must tolerate devices appearing only when the remote service domain is up.
- Study notes: APR and GPR share most router infrastructure; the main split is packet header validation and dispatch key (`dest_svc` vs `dest_port`).

## `sources/bpf-next/drivers/soc/qcom/cmd-db.c`
- Purpose: reader for Qualcomm Command DB stored in reserved memory, exposing lookup helpers by resource ID/address.
- Important symbols: on-memory structures `cmd_db_header`, `rsc_hdr`, `entry_header`; exported APIs `cmd_db_ready()`, `cmd_db_read_addr()`, `cmd_db_read_aux_data()`, `cmd_db_match_resource_addr()`, `cmd_db_read_slave_id()`.
- Dependencies/integration: probe maps a reserved-memory region from DT compatible `qcom,cmd-db`, validates magic, and exposes data through global singleton `cmd_db_header`. Optional debugfs dump prints parsed contents.
- Risks: all lookups depend on a single global pointer and implicit immutability of the reserved region. There is no bounds-check logic beyond trusting header counts/offsets in the shared memory image, so correctness relies on firmware-provided layout being valid.
- Study notes: resource IDs are fixed 8-byte fields matched with `strtomem_pad()`. VRM address comparison intentionally masks per-resource sub-address offsets.

## `sources/bpf-next/drivers/soc/qcom/icc-bwmon.c`
- Purpose: Qualcomm bandwidth monitor driver that measures traffic and retunes bandwidth OPPs using interrupt-driven thresholds.
- Important symbols: `struct icc_bwmon`, per-hardware `icc_bwmon_data`, large regmap field tables for BWMON v4/v5, and runtime helpers `bwmon_start()`, `bwmon_intr()`, `bwmon_intr_thread()`, `bwmon_set_threshold()`.
- Dependencies/integration: uses MMIO via regmap/regmap-fields, PM OPP bandwidth APIs (`dev_pm_opp_find_bw_*`, `dev_pm_opp_set_opp()`), IRQs, DT compatibles, and tracepoints from `trace_icc-bwmon.h`.
- Risks: the driver depends on a valid bandwidth OPP table and correct `count_unit_kb`/sample window tuning per compatible; wrong values would skew scaling decisions. Shared IRQ handling is explicit and remove uses manual `free_irq()` to avoid teardown ordering issues.
- Study notes: only zone 1 and zone 3 interrupts are intentionally used. Thresholds are reprogrammed after every interrupt so the monitor tracks the next lower/higher OPP boundary rather than using fixed bandwidth bands.

## `sources/bpf-next/drivers/soc/qcom/ice.c`
- Purpose: Qualcomm Inline Crypto Engine support library/driver, including optional Hardware Key Manager (HWKM) mode for wrapped keys.
- Important symbols: `struct qcom_ice`, register definitions for ICE and HWKM, exported APIs `qcom_ice_enable()`, `qcom_ice_resume()/suspend()`, `qcom_ice_program_key()`, `qcom_ice_evict_key()`, key-wrapping helpers, and `devm_of_qcom_ice_get()`.
- Dependencies/integration: depends on Qualcomm SCM firmware calls, clocks, MMIO, DT either via legacy consumer-local `ice` resources or `qcom,ice` phandle to a dedicated ICE node. Storage drivers are expected to consume this library and advertise the returned supported key type.
- Risks: raw-key vs wrapped-key mode is a global policy controlled by module parameter `qcom_ice.use_wrapped_keys`; callers must align their blk-crypto capabilities with that choice. HWKM support is gated by both ICE version and SCM capability, and resume must reinitialize HWKM state before key operations.
- Study notes: ICE v3/v4 only are accepted here. Wrapped-key programming goes through SCM and then enables the slot via `CRYPTOCFG`, while raw-key programming byte-swaps words to big endian before SCM submission.

## `sources/bpf-next/drivers/soc/qcom/kryo-l2-accessors.c`
- Purpose: serialized indirect access helpers for Kryo L2 registers via ARM64 system registers.
- Important symbols: `kryo_l2_set_indirect_reg()`, `kryo_l2_get_indirect_reg()`, global `l2_access_lock`, sysreg definitions `L2CPUSRSELR_EL1` and `L2CPUSRDR_EL1`.
- Dependencies/integration: ARM64-only low-level helper used by other Qualcomm code that needs indirect L2 register access; relies on barriers (`isb()`) and a raw spinlock for ordering/serialization.
- Risks/study notes: this file intentionally provides only transport/ordering, not policy. Callers remain responsible for register meaning, CPU affinity assumptions, and any higher-level synchronization with device state.
