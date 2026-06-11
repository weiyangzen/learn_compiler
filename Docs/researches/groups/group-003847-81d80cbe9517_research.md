## `sources/bpf-next/include/soc/mscc/ocelot_ana.h`
- Purpose: register field map for the Ocelot ANA block, covering MAC/VLAN learning, flooding, stream filtering, policing, CPU forwarding, PTP-facing ingress config, and per-port classification knobs.
- Important symbols: dense `BIT()`/`GENMASK()` helpers for ANA registers such as `ANA_TABLES_MACACCESS_*`, `ANA_PORT_*`, `ANA_CPUQ_*`, `ANA_POL_*`; command enums are encoded as macros like `MACACCESS_CMD_*`, `SFIDACCESS_CMD_*`, VLAN table commands, and per-register stride constants like `*_RSZ`/`*_GSZ`.
- Dependencies: relies on kernel bitfield macros being available through includers; no direct includes here, so users must already have `BIT`/`GENMASK` definitions in scope.
- Integration role: this is the ABI description layer used by switch driver code to compose raw register values for ANA MMIO/regmap access; it is not executable logic by itself.
- Risks: no typing or validation around field widths, many overlapping/tightly packed encodings, and a few areas with near-duplicate names make accidental wrong-mask/wrong-shift usage easy; comments are minimal, so semantic intent must be recovered from hardware docs or call sites.
- Study notes: group the file mentally by function: learning/table access, stream/TSN tables, per-port VLAN/QoS/VCAP/CPU forwarding, policing, and queue/CPU classification.

## `sources/bpf-next/include/soc/mscc/ocelot_dev.h`
- Purpose: bitfield definitions for the DEV block and associated PCS/MAC control registers for Ocelot ports.
- Important symbols: `DEV_CLOCK_CFG_*`, `DEV_MAC_*`, `DEV_EEE_CFG_*`, `DEV_MM_*` for frame preemption/mac-merge, and `PCS1G_*` / `DEV_PCS_FX100_*` for SGMII/100FX PCS control and status.
- Dependencies: implicit dependency on `BIT()`/`GENMASK()` macros; no local includes.
- Integration role: used by port bring-up code to reset MAC/PCS/PHY logic, set duplex/speed/IFG/EEE/preemption parameters, and read sticky link/error status.
- Risks: hardware-facing constants mix several functional units in one header, so misaddressed register use is easy if the caller does not keep target block separation clear.
- Study notes: the file naturally splits into MAC datapath control, EEE/preemption, 1G PCS autoneg/link status, and 100FX PCS control.

## `sources/bpf-next/include/soc/mscc/ocelot_hsio.h`
- Purpose: full register map for Ocelot HSIO/SerDes/PLL/temperature-sensor hardware.
- Important symbols: base offsets like `HSIO_PLL5G_CFG0`, `HSIO_S1G_*`, `HSIO_S6G_*`, `HSIO_HW_*`, plus thousands of field macros for PLL calibration, SerDes analog tuning, BIST, recovered clock selection, QSGMII, and temperature readout.
- Dependencies: implicit kernel bitfield macros only.
- Integration role: low-level PHY/SerDes configuration layer for switch initialization, interface mode selection, calibration, diagnostics, and board-specific tuning.
- Risks: very hardware-specific and calibration-heavy; wrong values can break link training entirely. The amount of analog-tuning surface means most safe usage should come from validated sequences elsewhere, not ad hoc composition.
- Study notes: treat it as three subdomains: global PLL/RCOMP, 1G SerDes lane controls, 6G SerDes lane controls, then small top-level HW/QSGMII/temp blocks.

## `sources/bpf-next/include/soc/mscc/ocelot_ptp.h`
- Purpose: public PTP/timestamping interface for the Ocelot switch driver.
- Important symbols: `OCELOT_MAX_PTP_ID`, `OCELOT_PTP_FIFO_SIZE`, pin configuration field macros like `PTP_PIN_CFG_*`, `PTP_CFG_*`, `PTP_PIN_ACTION_*`, and exported API functions such as `ocelot_ptp_gettime64`, `ocelot_ptp_adjfine`, `ocelot_ptp_enable`, `ocelot_init_timestamp`.
- Dependencies: explicit on `<linux/ptp_clock_kernel.h>` and `<soc/mscc/ocelot.h>` for `ptp_clock_info`, `ptp_clock_request`, and `struct ocelot`.
- Integration role: bridge between generic Linux PTP clock infrastructure and Ocelot-specific timestamp hardware.
- Risks: pin action values and clock-adjust bits are raw hardware encodings; correctness depends on paired implementation honoring domain/sync semantics and FIFO sizing.
- Study notes: this header is small and API-oriented; pair it with `ocelot_sys.h` PTP status/txstamp fields for the full picture.

## `sources/bpf-next/include/soc/mscc/ocelot_qsys.h`
- Purpose: register field definitions for the Ocelot QSYS egress scheduler/queue system.
- Important symbols: queue and scheduler config macros such as `QSYS_SE_CFG_*`, `QSYS_SE_CONNECT_*`, `QSYS_CIR_CFG_*`, `QSYS_EIR_CFG_*`, `QSYS_PREEMPTION_CFG_*`, `QSYS_TAG_CONFIG_*`, and TSN/TAS parameter/status registers.
- Dependencies: implicit `BIT()`/`GENMASK()` availability.
- Integration role: used by shaping, scheduling, preemption, timed-frame, TAS, and queue resource management code.
- Risks: scheduler topology is encoded through indices and counts only, so off-by-one or wrong-base calculations in call sites can silently miswire queue trees.
- Study notes: organize by features: port mode/statistics, resource/RED shaping, scheduler element tree, preemption/MM, and TAS/gate-control support.

## `sources/bpf-next/include/soc/mscc/ocelot_sys.h`
- Purpose: register fields for the SYS block, covering counters, pause handling, MAC flow control, timestamp extraction, and memory management state.
- Important symbols: `SYS_FRM_AGING_*`, `SYS_STAT_CFG_*`, `SYS_MAC_FC_CFG_*`, `SYS_PTP_STATUS_*`, `SYS_PTP_TXSTAMP_*`, `SYS_PTP_CFG_*`, and RAM init bits.
- Dependencies: implicit kernel bitfield macros.
- Integration role: common system-side support for statistics collection, pause/frame aging policy, and PTP TX timestamp FIFO handling.
- Risks: `SYS_PTP_*` encodings are part of a producer/consumer FIFO model; misuse can drop or misassociate timestamps. Counter view/clear programming is also easy to get wrong if shared concurrently.
- Study notes: the most integration-relevant pieces are the PTP status/next/txstamp registers and MAC flow-control configuration.

## `sources/bpf-next/include/soc/mscc/ocelot_vcap.h`
- Purpose: main Ocelot VCAP classifier API and data model, defining block metadata, key/action layouts, filter structs, and helper cookie IDs for driver-private rules.
- Important symbols: `struct vcap_props`, `struct vcap_field`, the `VCAP_*` block/type enums, IS1/IS2/ES0 key/action field enums, `struct ocelot_vcap_filter`, typed key unions (`ocelot_vcap_key_ipv4`, `..._arp`, etc.), `struct ocelot_vcap_action`, and filter API functions `ocelot_vcap_filter_add/del/replace`.
- Dependencies: explicit include of `<soc/mscc/ocelot.h>`; also relies on standard kernel types like `bool`, `u8`, `list_head`, `netlink_ext_ack`, and `struct ocelot_policer` via transitive includes.
- Integration role: core abstraction layer between Linux control-plane logic and raw VCAP TCAM packing; other driver code should operate in terms of these structs rather than raw bit offsets.
- Risks: large unions and many enum-indexed field tables mean layout mismatches between this API and the implementation tables are a major correctness hazard. Cookie-generation macros assume stable `num_phys_ports` sizing.
- Study notes: read in layers: block metadata, low-level TCAM cache/update registers, per-block field enums, typed key/action structs, then filter lifecycle APIs.

## `sources/bpf-next/include/soc/mscc/vsc7514_regs.h`
- Purpose: SoC-specific extern declarations for the VSC7514 Ocelot register description tables.
- Important symbols: `vsc7514_vcap_props[]`, `vsc7514_regfields[REGFIELD_MAX]`, and `vsc7514_regmap[TARGET_MAX]`.
- Dependencies: explicit include of `<soc/mscc/ocelot_vcap.h>`; also depends on declarations of `struct reg_field`, `REGFIELD_MAX`, `TARGET_MAX`, and target enums from broader Ocelot headers.
- Integration role: ties generic Ocelot driver logic to the concrete VSC7514 register layout and VCAP geometry.
- Risks: extern-only contract; any mismatch between declaration sizes and definition tables elsewhere will surface only at compile/link/runtime usage.
- Study notes: this is the entry point for SoC binding, not logic. Follow these symbols to the implementation tables when mapping block indices to real addresses.

## `sources/bpf-next/include/soc/nuvoton/clock-npcm8xx.h`
- Purpose: tiny helper for representing an NPCM8xx clock auxiliary device.
- Important symbols: `struct npcm_clock_adev` with `void __iomem *base` and embedded `struct auxiliary_device adev`; inline `to_npcm_clock_adev()`.
- Dependencies: `<linux/auxiliary_bus.h>` and `<linux/container_of.h>`.
- Integration role: shared type wrapper for auxiliary-device based clock/reset driver splitouts.
- Risks: assumes the auxiliary device really is embedded in `struct npcm_clock_adev`; misuse of the cast helper is unchecked.
- Study notes: there is no policy here, only object plumbing for driver layering.

## `sources/bpf-next/include/soc/qcom/cmd-db.h`
- Purpose: API for Qualcomm Command DB lookups, used to resolve resource IDs to RPMh/ARC/VRM/BCM metadata.
- Important symbols: `enum cmd_db_hw_type`, `cmd_db_read_addr`, `cmd_db_read_aux_data`, `cmd_db_match_resource_addr`, `cmd_db_read_slave_id`, `cmd_db_ready`.
- Dependencies: `<linux/err.h>` and config gating via `IS_ENABLED(CONFIG_QCOM_COMMAND_DB)`.
- Integration role: consumers can compile unconditionally and get either real implementations or stubbed `-ENODEV`/`ERR_PTR` behavior when the feature is disabled.
- Risks: stub semantics are asymmetric: `cmd_db_read_addr()` returns `0`, while others return errors. Callers must treat address `0` carefully to avoid false success.
- Study notes: this is a standard kernel optional-provider header pattern; audit callers for proper error handling under the disabled-config case.

## `sources/bpf-next/include/soc/qcom/ice.h`
- Purpose: public API for Qualcomm Inline Crypto Engine integration.
- Important symbols: lifecycle calls `qcom_ice_enable/resume/suspend`, key programming and eviction, key wrapping helpers (`generate`, `prepare`, `import`), software-secret derivation, and `devm_of_qcom_ice_get`.
- Dependencies: `<linux/blk-crypto.h>` and `<linux/types.h>`; uses `struct device` via prototype without direct include here.
- Integration role: abstraction layer for storage drivers that want hardware inline encryption without knowing ICE internals.
- Risks: cryptographic buffer sizes are fixed by blk-crypto constants; callers must use exact sizing and supported key types. The opaque `struct qcom_ice` keeps internals hidden but makes lifetime management entirely API-driven.
- Study notes: the API separates wrapped-key lifecycle from slot programming; that distinction is important when tracing storage-driver integrations.

## `sources/bpf-next/include/soc/qcom/kryo-l2-accessors.h`
- Purpose: declares indirect register access helpers for Kryo L2 cache/control registers.
- Important symbols: `kryo_l2_set_indirect_reg()` and `kryo_l2_get_indirect_reg()`.
- Dependencies: none included here; plain `u64` types assume prior type visibility in includers or global kernel context.
- Integration role: low-level architecture/platform support hook for code needing access to implementation-specific Kryo L2 registers.
- Risks: no context, locking, or ordering semantics are documented here; callers must know when indirect access is safe.
- Study notes: purely ABI surface; useful only together with architecture-specific implementation and caller sites.

## `sources/bpf-next/include/soc/qcom/ocmem.h`
- Purpose: API for Qualcomm OCMEM allocator, exposing client IDs and allocated buffer metadata.
- Important symbols: `enum ocmem_client`, opaque `struct ocmem`, `struct ocmem_buf`, and APIs `of_get_ocmem`, `ocmem_allocate`, `ocmem_free`.
- Dependencies: `<linux/device.h>`, `<linux/err.h>`, and config gating on `CONFIG_QCOM_OCMEM`.
- Integration role: lets device drivers request on-chip memory for performance/power-sensitive blocks while degrading cleanly to stubs when the feature is absent.
- Risks: current comment explicitly says multi-client allocation is not yet clever enough, so consumer assumptions about arbitration are unsafe. Disabled-config stubs return `ERR_PTR(-ENODEV)`.
- Study notes: only `OCMEM_GRAPHICS` is currently defined; the API shape suggests broader use, but the comment warns against overgeneralizing.

## `sources/bpf-next/include/soc/qcom/qcom-spmi-pmic.h`
- Purpose: identifiers and revision metadata for Qualcomm SPMI PMIC devices.
- Important symbols: large list of `*_SUBTYPE` constants, foundry/fab IDs, `struct qcom_spmi_pmic`, and `qcom_pmic_get()`.
- Dependencies: `<linux/device.h>`.
- Integration role: common PMIC identification layer for downstream/regulator/RTC/MFD-style drivers to branch on PMIC family and revision.
- Risks: subtype space is manual and sparse; callers should not assume continuity. The structure exposes raw revision fields, so policy is left entirely to consumers.
- Study notes: useful as a central subtype catalog; pair with call sites to see which fields are actually used for quirks.

## `sources/bpf-next/include/soc/qcom/rpmh.h`
- Purpose: public API for Qualcomm RPMh writes and cache invalidation.
- Important symbols: `rpmh_write`, `rpmh_write_async`, `rpmh_write_batch`, and `rpmh_invalidate`.
- Dependencies: `<soc/qcom/tcs.h>` and `<linux/platform_device.h>`; config-gated by `CONFIG_QCOM_RPMH`.
- Integration role: hides the transport details of sending TCS requests to the RPMh controller; clients submit `tcs_cmd` arrays and choose sync/async/batch behavior.
- Risks: disabled-config stubs always return `-ENODEV`, so consumers must propagate or handle that. Async semantics are split across this API and `tcs_cmd.wait`, which can be subtle.
- Study notes: read alongside `tcs.h`; that file defines the request payload model this header consumes.

## `sources/bpf-next/include/soc/qcom/spm.h`
- Purpose: minimal API for selecting Qualcomm SPM low-power modes.
- Important symbols: `enum pm_sleep_mode` and `spm_set_low_power_mode()`.
- Dependencies: none in this header.
- Integration role: platform power-management code uses this to push the desired standby/retention/power-collapse mode into an SPM driver instance.
- Risks: very thin contract; no return value or error reporting means callers must trust the driver state and input validity.
- Study notes: mode ordering is explicit via enum; actual register programming is elsewhere.

## `sources/bpf-next/include/soc/qcom/tcs.h`
- Purpose: core data structures and helper macros for Qualcomm TCS/RPMh command payloads.
- Important symbols: `MAX_RPMH_PAYLOAD`, `enum rpmh_state`, `struct tcs_cmd`, `struct tcs_request`, BCM-specific masks, and `BCM_TCS_CMD(...)`.
- Dependencies: `<linux/bitfield.h>` and `<linux/bits.h>` for `u32_encode_bits`, `BIT`, `GENMASK`.
- Integration role: shared command format between RPMh clients and the RPMh transport layer.
- Risks: comments clarify non-obvious `wait` semantics, especially the difference between per-command waiting and API-level sync/async behavior; misuse can produce unintended blocking or fire-and-forget writes.
- Study notes: the `addr` encoding packs slave ID and offset; that detail matters when correlating with Command DB addresses.

## `sources/bpf-next/include/soc/rockchip/pm_domains.h`
- Purpose: optional API for temporarily blocking/unblocking Rockchip PMU domain operations.
- Important symbols: `rockchip_pmu_block()` and `rockchip_pmu_unblock()`.
- Dependencies: config gate `CONFIG_ROCKCHIP_PM_DOMAINS`.
- Integration role: lets other Rockchip subsystems coordinate around PM domain transitions while remaining buildable without the provider.
- Risks: stubbed `rockchip_pmu_block()` returns success when disabled, which can hide missing functionality if callers assume real exclusion occurred.
- Study notes: classic optional-provider pattern; caller expectations around serialization should be checked carefully.

## `sources/bpf-next/include/soc/rockchip/rk3399_grf.h`
- Purpose: RK3399 PMU GRF register offsets and bitfields relevant to DDR type/bandwidth metadata.
- Important symbols: `RK3399_PMUGRF_OS_REG2`, `..._DDRTYPE`, `..._BW_CH0`, `..._BW_CH1`.
- Dependencies: expects `GENMASK()` in scope.
- Integration role: board/DRAM/system drivers can inspect boot firmware-populated GRF fields instead of rediscovering memory configuration.
- Risks: narrow scope and raw masks only; callers must know the register is PMUGRF, not general GRF, and interpret channel fields correctly.
- Study notes: pair with `rockchip_grf.h` for the DDR type enum values.

## `sources/bpf-next/include/soc/rockchip/rk3568_grf.h`
- Purpose: RK3568 PMUGRF register definitions for DRAM type and sysreg version metadata.
- Important symbols: `RK3568_PMUGRF_OS_REG2/3`, `..._DRAMTYPE_INFO`, `..._DRAMTYPE_INFO_V3`, `..._SYSREG_VERSION`.
- Dependencies: requires `GENMASK()` availability.
- Integration role: similar to RK3399 but adapted to RK3568 register layout/versioning.
- Risks: two DRAM type fields exist across OS_REG2 and OS_REG3; callers must choose the right one for the firmware/sysreg version in use.
- Study notes: the `V3` suffix hints at format evolution; inspect callers for compatibility branching.

## `sources/bpf-next/include/soc/rockchip/rk3588_grf.h`
- Purpose: RK3588 PMUGRF register definitions for DRAM type, bandwidth, channel info, and LPDDR5 mode metadata.
- Important symbols: `RK3588_PMUGRF_OS_REG2/3/4/5/6`, `..._CH_INFO`, `..._LP5_BANK_MODE`, `..._LP5_CKR`.
- Dependencies: requires `BIT()`/`GENMASK()`.
- Integration role: exposes richer memory-topology information than earlier Rockchip parts, likely for DRAM controller, devfreq, or diagnostics code.
- Risks: LPDDR5-specific fields are easy to misuse on non-LPDDR5 systems; callers should gate interpretation on DDR type.
- Study notes: this is the richest of the Rockchip GRF headers and should be read with `rockchip_grf.h` first.

## `sources/bpf-next/include/soc/rockchip/rockchip_grf.h`
- Purpose: common Rockchip DDR type enumeration.
- Important symbols: `ROCKCHIP_DDRTYPE_*` values from DDR3 through LPDDR5.
- Dependencies: none.
- Integration role: shared semantic layer for interpreting SoC-specific GRF DDR type fields.
- Risks: enum values are hardware encodings, not arbitrary software IDs; consumers should not reorder or reinterpret them.
- Study notes: tiny but central to decoding the GRF headers above.

## `sources/bpf-next/include/soc/rockchip/rockchip_sip.h`
- Purpose: SMCCC/Rockchip SIP call IDs and subcommands for suspend and DRAM-frequency management.
- Important symbols: `ROCKCHIP_SIP_SUSPEND_MODE`, `ROCKCHIP_SIP_DRAM_FREQ`, and the `ROCKCHIP_SIP_CONFIG_DRAM_*` selector constants.
- Dependencies: none.
- Integration role: lets kernel code build SMC calls into Rockchip firmware for suspend/DRAM operations.
- Risks: these are firmware ABI numbers; incorrect usage is not type-safe and can cause hard-to-debug firmware interaction failures.
- Study notes: no wrapper APIs here, only constants. Real semantics live in the call sites and firmware contract.

## `sources/bpf-next/include/soc/sa1100/pwer.h`
- Purpose: wake-source configuration API for SA1100-family GPIO and system-controller interrupts.
- Important symbols: `sa11x0_gpio_set_wake()` and `sa11x0_sc_set_wake()`.
- Dependencies: none.
- Integration role: platform IRQ/power code uses these hooks to mark wake-capable sources.
- Risks: simple ABI with no context about locking or valid IRQ/GPIO ranges.
- Study notes: extremely small header; value is in the implementation and callers.

## `sources/bpf-next/include/soc/sifive/sifive_ccache.h`
- Purpose: notifier registration API for SiFive composable cache controller error reporting.
- Important symbols: `register_sifive_ccache_error_notifier`, `unregister_sifive_ccache_error_notifier`, and error type constants `SIFIVE_CCACHE_ERR_TYPE_CE/UE`.
- Dependencies: requires `struct notifier_block` visibility from includers.
- Integration role: lets other subsystems subscribe to cache correctable/uncorrectable error events.
- Risks: extern-only interface with no compile-time guard here; users must ensure provider availability elsewhere.
- Study notes: the interface is intentionally narrow and event-driven.

## `sources/bpf-next/include/soc/spacemit/ccu.h`
- Purpose: shared auxiliary-device wrapper for SpacemiT CCU reset-controller children.
- Important symbols: `struct spacemit_ccu_adev` with embedded `auxiliary_device` and `regmap`, plus `to_spacemit_ccu_adev()`.
- Dependencies: `<linux/auxiliary_bus.h>` and `<linux/regmap.h>`.
- Integration role: common object type for modular clock/reset drivers using a shared syscon/regmap backend.
- Risks: casting helper assumes correct embedding; no validation exists.
- Study notes: foundational plumbing header for the two SpacemiT syscon headers below.

## `sources/bpf-next/include/soc/spacemit/k1-syscon.h`
- Purpose: K1 SoC syscon register-offset catalog for clocks, resets, PLLs, and peripheral gates.
- Important symbols: large sets of offsets grouped by APBS, MPMU, APBC, APMU, RCPU, RCPU2, and APBC2; notable lock bits like `POSR_PLL1_LOCK..PLL3_LOCK`.
- Dependencies: includes local `"ccu.h"` and relies on `BIT()`.
- Integration role: canonical address map used by K1 clock/reset drivers to program syscon-backed gates and PLL status.
- Risks: offset-only header with many similarly named domains; confusing block base selection in callers is the main hazard.
- Study notes: best read by bus/power domain grouping rather than linearly.

## `sources/bpf-next/include/soc/spacemit/k3-syscon.h`
- Purpose: K3 SoC syscon register-offset catalog, similar to K1 but much broader.
- Important symbols: expanded PLL set (`PLL1`..`PLL8`), richer APBC/APMU/DCIU/RCPU/RPMU register offsets, and PLL lock bits `POSR_PLL1_LOCK..PLL8_LOCK`.
- Dependencies: includes local `"ccu.h"` and uses `BIT()`.
- Integration role: hardware map for K3 clock/reset/power-controller drivers built on the same auxiliary/regmap pattern as K1.
- Risks: very large namespace with several register spaces and repeated peripheral classes; copy/paste mistakes across domains are plausible.
- Study notes: compare against K1 to see platform evolution; shared naming suggests common driver patterns with SoC-specific tables.

## `sources/bpf-next/include/soc/starfive/reset-starfive-jh71x0.h`
- Purpose: auxiliary-device wrapper for StarFive JH71x0 reset controller subdevices.
- Important symbols: `struct jh71x0_reset_adev` containing MMIO base and `auxiliary_device`; macro `to_jh71x0_reset_adev`.
- Dependencies: `<linux/auxiliary_bus.h>`, `<linux/compiler_types.h>`, `<linux/container_of.h>`.
- Integration role: type-safe-ish container glue for separating reset functionality into an auxiliary device.
- Risks: macro cast is unchecked and depends on correct embedding/layout.
- Study notes: functionally analogous to the NPCM and SpacemiT helper headers.

## `sources/bpf-next/include/soc/tegra/ahb.h`
- Purpose: external declaration for enabling SMMU on Tegra AHB.
- Important symbols: `tegra_ahb_enable_smmu(struct device_node *ahb)`.
- Dependencies: requires `struct device_node` visibility via includers.
- Integration role: hook for Tegra platform code to turn on AHB-side SMMU behavior during setup.
- Risks: header provides no feature guards, return-code semantics, or context about required DT node state.
- Study notes: very small ABI-only header; usefulness depends entirely on implementation and callers.
