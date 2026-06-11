## `sources/bpf-next/drivers/pmdomain/marvell/pxa1908-power-controller.c`
Purpose: auxiliary-driver-backed generic PM domain provider for Marvell PXA1908 APMU domains (`vpu`, `gpu`, `gpu2d`, `isp`, `dsi`, `audio`).

Important symbols/configuration: `struct pxa1908_pd[_ctrl/_data]`, `domains[]`, `DOMAIN()` macro, APMU register offsets, per-domain special cases in `pxa1908_pd_is_on()`, `pxa1908_*_power_on/off()`. `keep_on` and `GENPD_FLAG_ALWAYS_ON` are used to keep DSI alive until a real DSI driver exists.

Dependencies: generic PM domains, `regmap`, `syscon_node_to_regmap()`, DT power IDs from `dt-bindings/power/marvell,pxa1908-power.h`, auxiliary bus binding `"clk_pxa1908_apmu.power"`.

Integration role: initializes a onecell genpd provider on the parent OF node, syncing software state with current hardware state at probe and removing/powering down non-persistent domains at remove.

Risks/study notes: static global `domains[]` means driver instances would share mutable state, so it assumes one controller instance. Power-on/off sequencing is mostly raw register writes with short poll windows; timeout handling logs errors but does not attempt recovery. DSI/AUDIO bypass the main status register path, so their semantics differ from the other four domains.

## `sources/bpf-next/drivers/pmdomain/mediatek/Kconfig`
Purpose: build-time menu for MediaTek/Airoha PM-domain drivers.

Important symbols/configuration: `MTK_SCPSYS`, `MTK_SCPSYS_PM_DOMAINS`, `MTK_MFG_PM_DOMAIN`, `AIROHA_CPU_PM_DOMAIN`. `MTK_MFG_PM_DOMAIN` is explicitly required for Mali GPU support on MT8196/MT6991. `AIROHA_CPU_PM_DOMAIN` depends on SMCCC.

Dependencies: OF, PM, REGMAP, `PM_GENERIC_DOMAINS`, `MAILBOX`, `COMMON_CLK`, `HAVE_ARM_SMCCC`, `MTK_INFRACFG`; `MTK_MFG_PM_DOMAIN` implies `MTK_GPUEB_MBOX`.

Integration role: selects which implementation objects in the sibling `Makefile` are built.

Risks/study notes: there are two parallel MediaTek generic-domain implementations in this subset (`mtk-scpsys` and `mtk-pm-domains`); config split indicates old and new controller families coexist rather than one replacing the other.

## `sources/bpf-next/drivers/pmdomain/mediatek/Makefile`
Purpose: maps Kconfig symbols to object files.

Important symbols/configuration: `mtk-mfg-pmdomain.o`, `mtk-scpsys.o`, `mtk-pm-domains.o`, `airoha-cpu-pmdomain.o`. Special-case `CFLAGS_REMOVE_airoha-cpu-pmdomain.o += $(CC_FLAGS_FTRACE)` under Thumb2+Clang.

Dependencies: compiler mode knobs `CONFIG_THUMB2_KERNEL`, `CONFIG_CC_IS_CLANG`, `CC_FLAGS_FTRACE`.

Integration role: ensures Airoha SMCCC code is built without profiling hooks that would conflict with `r7` frame-pointer use.

Risks/study notes: the Thumb2/Clang guard is ABI-sensitive and specifically tied to SMCCC calling conventions; any future profiling/instrumentation change around this file should be checked against this exception.

## `sources/bpf-next/drivers/pmdomain/mediatek/airoha-cpu-pmdomain.c`
Purpose: exposes an Airoha CPU PM domain plus a read-only CPU clock view backed by secure monitor calls.

Important symbols/configuration: SMCCC opcodes `AIROHA_SIP_AVS_HANDLE`, `AIROHA_AVS_OP_FREQ_DYN_ADJ`, `AIROHA_AVS_OP_GET_FREQ`; `struct airoha_cpu_pmdomain_priv`; clock ops `airoha_cpu_pmdomain_clk_ops`; genpd callback `airoha_cpu_pmdomain_set_performance_state()`.

Dependencies: `arm_smccc_1_1_invoke()`, clock framework, generic PM domains, OF clock provider, compatible `"airoha,en7581-cpufreq"`.

Integration role: provides cpufreq-facing clock rate reads and lets genpd performance-state requests translate into ATF/SMC frequency changes.

Risks/study notes: `determine_rate()` is a stub returning success without changing `req`, so consumers must not expect real rate selection help. SMCCC result handling is minimal: only bit 0 of `res.a0` is checked on set-performance; richer firmware error signaling would be lost.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt6735-pm-domains.h`
Purpose: SoC description table for MT6735 domains used by the common `mtk-pm-domains` driver.

Important symbols/configuration: `scpsys_domain_data_mt6735[]`, `mt6735_scpsys_data`; per-domain `sta_mask`, `ctl_offs`, SRAM bits, and `bp_cfg` bus-protection entries.

Dependencies: shared schema in `mtk-pm-domains.h`, DT IDs from `mediatek,mt6735-power-controller.h`.

Integration role: pure data source for probe-time domain creation.

Risks/study notes: `VEN` uses raw `BIT(8)` instead of a named `PWR_STATUS_*` macro, so that entry is worth double-checking against hardware docs. Only some domains declare bus protection, implying others rely solely on SRAM/power control sequencing.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt6795-pm-domains.h`
Purpose: MT6795 SCPSYS domain metadata.

Important symbols/configuration: `scpsys_bus_prot_blocks_mt6795[]` declares `BUS_PROT_BLOCK_INFRA`; domain table includes `vdec`, `venc`, `isp`, `mm`, `mjc`, `audio`, `mfg_async`, `mfg_2d`, `mfg`.

Dependencies: shared bus-protection macros and DT IDs from `mt6795-power.h`.

Integration role: feeds the generic Mediatek direct-control driver with offsets, masks, and bus-protection sequences.

Risks/study notes: `MJC` uses literal offset `0x298` and `BIT(20)` status rather than shared macros, which looks like a one-off hardware block. The `mfg` path has the richest protection mask set and is likely a key bring-up dependency chain.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt6893-pm-domains.h`
Purpose: MT6893 SoC-specific direct-control domain table with extensive multi-step bus protection data.

Important symbols/configuration: many local `MT6893_TOP_AXI_PROT_*` definitions plus `scpsys_domain_data_mt6893[]`; uses reused MT8192 register layout where possible. Domains span connectivity, GPU slices, ISP/VDEC/VENC/MDP/DISP/AUDIO/ADSP/CAM families.

Dependencies: `infracfg.h`, MT6893 DT power IDs, shared macros in `mtk-pm-domains.h`, and reused MT8192 protection register definitions.

Integration role: configures the common driver for a newer SoC with many staged protection handshakes.

Risks/study notes: `MT6893_POWER_DOMAIN_ADSP` is named `"audio"` in the table, producing a duplicate visible domain name with the real audio domain; that is worth studying because user-visible genpd names may collide. The file heavily mixes locally defined bits with MT8192 macros, so reuse assumptions are central to correctness.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8167-pm-domains.h`
Purpose: MT8167 domain definitions for the common Mediatek PM-domain driver.

Important symbols/configuration: extra status bits `MT8167_PWR_STATUS_MFG_2D` and `_MFG_ASYNC`; domain table for `mm`, `vdec`, `isp`, `mfg_async`, `mfg_2d`, `mfg`, `conn`; `ACTIVE_WAKEUP` is enabled on several user-facing blocks.

Dependencies: shared domain/bus-protection framework and `mt8167-power.h`.

Integration role: data-only description consumed during `scpsys_probe()`.

Risks/study notes: `mfg_async` lacks SRAM ack bits, unlike other GPU-related domains, so its power sequencing semantics differ. Bus protection for `conn` is more elaborate than for most entries here.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8173-pm-domains.h`
Purpose: MT8173 metadata for the newer `mtk-pm-domains` driver.

Important symbols/configuration: domains for multimedia, GPU tiers, USB, audio; `scpsys_bus_prot_blocks_mt8173[] = { BUS_PROT_BLOCK_INFRA }`; `mfg_async` carries `MTK_SCPD_DOMAIN_SUPPLY`.

Dependencies: `mt8173-power.h`, shared Mediatek PM-domain header.

Integration role: one of the SoC tables selected by OF compatible in `mtk-pm-domains.c`.

Risks/study notes: this overlaps in SoC coverage with legacy `mtk-scpsys.c`, which also supports MT8173 but via a different data model. That dual support is an important study point for migration history and DTS compatibility.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8183-pm-domains.h`
Purpose: MT8183 direct-control domain catalog with both INFRA and SMI bus-protection backends.

Important symbols/configuration: `scpsys_bus_prot_blocks_mt8183[] = { BUS_PROT_BLOCK_INFRA, BUS_PROT_BLOCK_SMI }`; domain table includes graphics, display, camera, codec, VPU. Uses `BUS_PROT_WR`, `BUS_PROT_WR_IGN`, and SMI clamp protection entries.

Dependencies: `mt8183-power.h`, shared Mediatek PM-domain framework, SMI clamp registers/macros.

Integration role: supplies mixed access-controller choreography for display/media blocks.

Risks/study notes: multiple domains use `_IGN` variants, meaning clear-ack is intentionally ignored on some steps; that relaxes sequencing and is worth understanding when debugging suspend/resume issues. `VPU_CORE{0,1}` add `MTK_SCPD_SRAM_ISO`, making them special among the listed domains.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8186-pm-domains.h`
Purpose: MT8186 domain descriptors with many `_IGN` bus-protection steps.

Important symbols/configuration: GPU slice domains, USB, display/image/camera/video blocks, connectivity, ADSP pieces. Caps include `KEEP_DEFAULT_OFF`, `DOMAIN_SUPPLY`, `ACTIVE_WAKEUP`, `SRAM_ISO`.

Dependencies: `mt8186-power.h` plus shared framework macros.

Integration role: drives the generic probe path for a large heterogeneous domain graph.

Risks/study notes: almost every bus-protection rule uses `BUS_PROT_WR_IGN`, so bring-up tolerates missing clear acks by design. Some domains such as `ADSP_AO` and `ADSP_INFRA` omit SRAM fields entirely, signaling simplified or always-retained control paths.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8188-pm-domains.h`
Purpose: MT8188 SCPSYS data tables with direct-control domains, external buck isolation, and always-on ADSP pieces.

Important symbols/configuration: `scpsys_bus_prot_blocks_mt8188[]`, large `scpsys_domain_data_mt8188[]`; domains include GPU tiers, PCIe/PEXTP, ethernet, HDMI/DP, ADSP split, audio, VPP/VDO pipelines, codec, IMG/CAM vcores. Uses `ext_buck_iso_offs/mask` and caps like `EXT_BUCK_ISO`, `ALWAYS_ON`, `SRAM_ISO`.

Dependencies: `mediatek,mt8188-power.h`, shared PM-domain schema.

Integration role: exercises most advanced direct-control features in `mtk-pm-domains.c`, especially external buck isolation and multi-step protection.

Risks/study notes: several names expose hierarchy (`img_vcore`, `cam_vcore`, `adsp_ao`) rather than leaf IPs, so consumers may need to model supply dependencies carefully. `CSIRX_TOP` is named `"pextp_csirx_top"`, which is unusual and worth checking against DT expectations.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8189-pm-domains.h`
Purpose: MT8189 domain metadata with split status-register banks and extensive protection register definitions.

Important symbols/configuration: custom `MT8189_SPM_PWR_STATUS*` and protection register offsets; `scpsys_bus_prot_blocks_mt8189[] = { INFRA, SMI }`; domains cover audio/ADSP, ISP, camera, display/media, USB, GPU, PCIe. Uses `BUS_PROT_WR_IGN_SUBCLK` for `MM_INFRA`.

Dependencies: `mediatek,mt8189-power.h`, shared domain framework.

Integration role: configures the generic driver for more complex register layouts, including MSB and XPU power-status spaces.

Risks/study notes: `MM_INFRA` explicitly splits bus protection into pre/post-subsys-clock phases, and `mtk-pm-domains.c` has dedicated logic for that case; this header is the reason that special-case exists. Several domains are `KEEP_DEFAULT_OFF`, so default boot-state mismatches will emit warnings.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8192-pm-domains.h`
Purpose: MT8192 SoC domain definitions for the common direct-control path.

Important symbols/configuration: INFRA-only protection block; domains include audio/conn, GPU slices, display/media, camera/raw blocks, codecs, IPE/ISP/ISP2. Uses both normal and `_IGN` bus-protection forms.

Dependencies: `mt8192-power.h`, shared PM-domain abstractions.

Integration role: also serves as a template reused by MT6893 for similar register layouts.

Risks/study notes: `MFG0`/`MFG1` carry `DOMAIN_SUPPLY`, later MFG slices do not, indicating top-level vs subordinate GPU rail handling. Display bus-protection order is longer than most domains and likely sensitive.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8195-pm-domains.h`
Purpose: MT8195 domain catalog for the new Mediatek controller.

Important symbols/configuration: direct-control domains spanning PCIe, CSI, ethernet, ADSP/audio, GPU slices, VPP/VDO/WPE, video codec, image/camera blocks. Many entries use staged INFRA and VDNR protection rules.

Dependencies: `mt8195-power.h`, shared bus-protection/type/caps definitions.

Integration role: input data for `mtk-pm-domains.c`; especially rich in multimedia and GPU topology.

Risks/study notes: `SSUSB_PCIE_PHY` is both `ACTIVE_WAKEUP` and `ALWAYS_ON`, unlike neighboring PCIe blocks. `EPD_TX` name may deserve verification against platform documentation because similar platforms often use `EDP`.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8196-pm-domains.h`
Purpose: MT8196/MT6991 power-domain metadata covering both direct-control domains and hardware-voter-managed domains.

Important symbols/configuration: local INFRA/SPM bus-protection register definitions; `scpsys_domain_data_mt8196[]` for direct-control blocks; `scpsys_hwv_domain_data_mt8196[]` and `hfrpsys_hwv_domain_data_mt8196[]` for HW voter domains; three exported `scpsys_soc_data` instances with different `type` values.

Dependencies: `mediatek,mt8196-power.h`, shared schema including `SCPSYS_MTCMOS_TYPE_DIRECT_CTL` and `SCPSYS_MTCMOS_TYPE_HW_VOTER`.

Integration role: enables one driver source to bind three MT8196-compatible controller flavors: classic direct control, SCP HWV, and HFRP HWV.

Risks/study notes: this is the only file here that mixes direct-control and HW-voter tables in one SoC family, so understanding `type` dispatch in `mtk-pm-domains.c` is essential. Modem and RTFF-related caps appear only here and drive special sequencing paths. The file also introduces SPM-backed bus protection, not just INFRA/SMI.

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8365-pm-domains.h`
Purpose: MT8365 domain data with custom helper macros for INFRA, INFRA_NAO, and SMI protection sequencing.

Important symbols/configuration: `MT8365_BUS_PROT_*` macros, `scpsys_bus_prot_blocks_mt8365[]`, and domain entries for `mm`, `venc`, `audio`, `conn`, `mfg`, `cam`, `vdec`, `apu`, `dsp`. `mm` sets `STRICT_BUS_PROTECTION` and `HAS_INFRA_NAO`.

Dependencies: `mediatek,mt8365-power.h`, shared PM-domain header plus NAO/SMI infrastructure.

Integration role: demonstrates the most specialized bus-protection description style in this subset, including inverted/reg-update protection entries.

Risks/study notes: `mm` is the clearest example of why `mtk-pm-domains.c` separates strict bus protection and INFRA_NAO handling. The macro layer hides substantial complexity, so tracing expansions is useful when studying sequencing bugs.

## `sources/bpf-next/drivers/pmdomain/mediatek/mtk-mfg-pmdomain.c`
Purpose: specialized PM domain driver for MediaTek MFlexGraphics/GPUEB-controlled GPUs, exporting a genpd, OPP-backed performance states, clocks, and an nvmem view of shared firmware data.

Important symbols/configuration: `struct mtk_mfg`, firmware ABI enums/structs (`mtk_mfg_ipi_cmd`, `mtk_mfg_ipi_msg`, `mtk_mfg_opp_entry`), shared-memory register map `GF_REG_*`, mailbox setup in `mtk_mfg_init_mbox()`, variant hook `mtk_mfg_mt8196_variant`, genpd callbacks `mtk_mfg_power_on/off` and `mtk_mfg_set_performance`.

Dependencies: mailbox channels `"gpufreq"` and `"sleep"`, reserved memory, regulators, clocks, GPUEB firmware shared-memory ABI, dynamic OPP framework, clock provider framework, nvmem provider framework, OF compatible `"mediatek,mt8196-gpufreq"`.

Integration role: bridges Linux genpd/devfreq-style consumers to firmware-managed GPU DVFS and power control, while also publishing `gpu-core`/`gpu-stack` clocks and a `shader-present` nvmem cell.

Risks/study notes: `mtk_mfg_send_ipi()` waits on a completion that is never reinitialized before subsequent sends, so later messages may observe stale completion state. `mtk_mfg_init_nvmem_provider()` sets `config.size = 4` even though reads are done from a larger shared region and a cell is added at offset `GF_REG_SHADER_PRESENT`; that looks inconsistent. The function comment for `mtk_mfg_send_ipi()` says the response pointer is assigned back to `@msg`, but the local reassignment does not escape the function. OPP ingestion trusts firmware tables but guards only count and zero-entry checks.

## `sources/bpf-next/drivers/pmdomain/mediatek/mtk-pm-domains.c`
Purpose: current generic Mediatek PM-domain controller implementation supporting both direct MTCMOS control and hardware-voter-controlled domains across many SoCs.

Important symbols/configuration: core structs `scpsys`, `scpsys_domain`; sequencing helpers for SRAM, bus protection, direct-control power (`scpsys_power_on/off`), HW voter (`scpsys_hwv_power_on/off`), RTFF save/restore, modem-specific power sequence, bus-protection regmap lookup, and OF match table tying compat strings to SoC data headers.

Dependencies: `regmap`, `syscon`, generic PM domains, clocks, regulators, `infracfg`, optional SMCCC secure call path (`scpsys_sec_infra_power_on()`), all SoC header tables in this directory.

Integration role: probe builds `genpd_onecell_data` from child nodes, optionally nests subdomains from DT hierarchy, and registers an OF genpd provider. It is the execution engine behind all `mtXXXX-pm-domains.h` data tables.

Risks/study notes: child clock splitting is based on `clock-names` containing `'-'`; names with hyphens are treated as subsystem clocks, which is a convention-heavy parser. Error cleanup powers off and removes domains but cannot unregister the provider once added, so sequencing failures before provider registration matter most. MT8189’s split bus-protection flow and MT8196’s HW-voter path are the key newer control-flow branches to study.

## `sources/bpf-next/drivers/pmdomain/mediatek/mtk-pm-domains.h`
Purpose: shared schema/macros for the new Mediatek PM-domain driver and SoC tables.

Important symbols/configuration: capability bits `MTK_SCPD_*`, shared SPM register/status macros, bus-protection machinery (`BUS_PROT_WR`, `_IGN`, `_UPDATE`, `_IGN_SUBCLK`), data structures `scpsys_bus_prot_data`, `scpsys_domain_data`, `scpsys_hwv_domain_data`, `scpsys_soc_data`, and enums for RTFF and controller types.

Dependencies: intended for inclusion by all `mtXXXX-pm-domains.h` tables and `mtk-pm-domains.c`.

Integration role: defines the declarative contract between SoC data headers and the runtime driver.

Risks/study notes: `MTK_SCPD_CAPS()` dispatches to either `data` or `hwv_data`, which is why the runtime code can share helpers across direct-control and HWV domains. `SPM_MAX_BUS_PROT_DATA` is fixed at 7, so SoC files with long protection sequences are bounded by this schema.

## `sources/bpf-next/drivers/pmdomain/mediatek/mtk-scpsys.c`
Purpose: legacy MediaTek SCPSYS PM-domain implementation for older SoCs, separate from the newer data-driven `mtk-pm-domains.c`.

Important symbols/configuration: local `scp_domain_data`, `scp_domain`, `scp_soc_data`; direct power sequencing `scpsys_power_on/off`; platform-specific static domain arrays for MT2701, MT2712, MT6797, MT7622, MT7623A, MT8173; subdomain arrays for selected SoCs.

Dependencies: clocks, regulators, `infracfg` bus-protection helpers, generic PM domains, syscon, DT compatibles such as `"mediatek,mt2701-scpsys"` and `"mediatek,mt8173-scpsys"`.

Integration role: older built-in provider that registers onecell genpd data and hardcoded parent/subdomain topology from static C tables rather than child-node-described domains.

Risks/study notes: MT8173 appears in both this driver and the newer `mtk-pm-domains` stack, so compatible strings determine which model is used. This driver has a simpler single-mask bus-protection model and no HW-voter/RTFF/ext-buck support, which marks the architectural difference from the newer framework.

## `sources/bpf-next/drivers/pmdomain/qcom/Kconfig`
Purpose: Kconfig menu for Qualcomm PM-domain-related drivers.

Important symbols/configuration: `QCOM_CPR`, `QCOM_RPMHPD`, `QCOM_RPMPD`. CPR selects `PM_OPP` and `REGMAP`; RPM power-domain drivers expose performance-state-controlled voltage rails via RPM/RPMh.

Dependencies: QCOM platform support symbols like `QCOM_RPMH`, `QCOM_COMMAND_DB`, `QCOM_SMD_RPM`, OF, PM.

Integration role: build gating for Qualcomm-specific PM-domain objects in the local `Makefile`.

Risks/study notes: unlike the Mediatek section, this menu does not define a classic generic-power-domain controller here; it mostly gates voltage/performance-state backends.

## `sources/bpf-next/drivers/pmdomain/qcom/Makefile`
Purpose: object list for Qualcomm PM-domain support.

Important symbols/configuration: `cpr.o`, `rpmpd.o`, `rpmhpd.o`.

Dependencies: corresponding Kconfig symbols `CONFIG_QCOM_CPR`, `CONFIG_QCOM_RPMPD`, `CONFIG_QCOM_RPMHPD`.

Integration role: minimal build glue tying Qualcomm PM-domain/voltage-domain drivers into the kernel.

Risks/study notes: no special per-object flags or architecture exceptions are present here, unlike the Mediatek `Makefile`, so complexity lives in the driver sources rather than the build rules.
