## `sources/bpf-next/drivers/pmdomain/qcom/cpr.c`
Purpose: Qualcomm CPR (Core Power Reduction) closed-loop voltage scaling driver exposing a `generic_pm_domain` that tracks CPU OPP/performance state and tunes regulator voltage from CPR hardware feedback. Important symbols: `struct cpr_drv`, `struct cpr_desc`, `struct fuse_corner`/`corner`, register macros for RBCPR/RBIF, IRQ path `cpr_irq_handler()`, OPP/fuse setup in `cpr_fuse_corner_init()` and `cpr_corner_init()`, and SoC data `qcs404_cpr_desc`/`qcs404_acc_desc`. Dependencies/integration: MMIO CPR block, `vdd-apc` regulator, nvmem fuse cells, OPP tables with `qcom,opp-fuse-level`, genpd attach to CPU device, optional TCSR/regmap ACC programming, debugfs, and platform DT match `"qcom,qcs404-cpr"`. Risks/study notes: lots of hardware-state coupling and sequencing around IRQ ack/nack, saved control state, and direction-aware voltage changes; correctness depends on fuse naming conventions, regulator linear step support, and OPP-required-opps mapping.

## `sources/bpf-next/drivers/pmdomain/qcom/rpmhpd.c`
Purpose: RPMh-backed Qualcomm power domain provider translating generic PM-domain on/off/performance-state requests into RPMh ARC corner votes. Important symbols: `struct rpmhpd`, `rpmhpd_aggregate_corner()`, `rpmhpd_send_corner()`, `rpmhpd_update_level_mapping()`, `rpmhpd_sync_state()`, and the many static SoC descriptor tables mapping power-domain IDs to reusable `rpmhpd` instances. Dependencies/integration: relies on Qualcomm command DB (`cmd_db_read_addr`, aux-data level mapping, slave ID checks), RPMh transport (`rpmh_write`, `rpmh_write_async`), DT bindings for domain IDs, and genpd onecell provider/subdomain relationships. Risks/study notes: state is stored in long-lived static domain objects reused across SoC descriptors, so probe ordering and single-instance assumptions matter; pre-sync behavior intentionally clamps votes to max level, and peer/active-only aggregation is the core concept to understand.

## `sources/bpf-next/drivers/pmdomain/qcom/rpmpd.c`
Purpose: legacy Qualcomm RPM-SMD power-domain provider for older SoCs, sending enable/corner/floor votes over the SMD RPM interface. Important symbols: `struct rpmpd`, `struct rpmpd_req`, resource/operation key constants (`RPMPD_*`, `KEY_*`), `rpmpd_send_enable()`, `rpmpd_aggregate_corner()`, `rpmpd_set_performance()`, and per-SoC descriptor arrays with `max_state`. Dependencies/integration: depends on parent `qcom_smd_rpm` device, DT-compatible match tables, genpd onecell/subdomain setup, and SMD RPM write API. Risks/study notes: semantics differ from `rpmhpd` because this path explicitly toggles enable state and always sends VFC/VFL updates even when the domain is disabled; static objects are again reused across SoCs, so global mutable state and `sync_state` behavior are central.

## `sources/bpf-next/drivers/pmdomain/renesas/Kconfig`
Purpose: build-time selection menu for Renesas PM-domain support, split into family-level cores (`SYSC_RCAR`, `SYSC_RCAR_GEN4`, `SYSC_RMOBILE`) and per-SoC tables. Important symbols/configuration: each SoC `config SYSC_*` is `bool ... if COMPILE_TEST` and `select`s the right family core. Dependencies/integration: gated by `SOC_RENESAS`; Makefiles consume these symbols to compile the table files and core implementation. Risks/study notes: no runtime logic here, but missing/selecting the wrong family symbol would omit the required shared backend.

## `sources/bpf-next/drivers/pmdomain/renesas/Makefile`
Purpose: maps Renesas Kconfig symbols to object files. Important symbols/configuration: one object per SoC table plus family core objects `rcar-sysc.o`, `rcar-gen4-sysc.o`, and `rmobile-sysc.o`. Dependencies/integration: this is the only place wiring SoC descriptors into the final build. Risks/study notes: object inclusion must stay consistent with Kconfig symbol names; mismatches break DT-compatible support silently at build time.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7742-sysc.c`
Purpose: SoC-specific RZ/G1H/R8A7742 power-area description for the generic R-Car SYSC core. Important symbols: `r8a7742_areas[]` and exported `r8a7742_sysc_info`; hierarchy covers always-on, CA15/CA7 clusters and CPUs, plus `rgx`. Dependencies/integration: consumed via `rcar-sysc.c` DT match and uses IDs from `<dt-bindings/power/r8a7742-sysc.h>`. Risks/study notes: correctness is entirely in area offsets/bits/parent IDs and flags like `PD_SCU`/`PD_CPU_NOCR`.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7743-sysc.c`
Purpose: RZ/G1M/R8A7743 SYSC area table. Important symbols: `r8a7743_areas[]`, `r8a7743_sysc_info`; defines always-on, CA15 SCU/CPUs, and `sgx`. Dependencies/integration: plugs into `rcar-sysc` using the matching dt-binding IDs. Risks/study notes: minimal file; study the parent relationships and lack of quirks/extmask customizations.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7745-sysc.c`
Purpose: RZ/G1E/R8A7745 SYSC area map. Important symbols: `r8a7745_areas[]`, `r8a7745_sysc_info`; models CA7 SCU/CPUs and `sgx`. Dependencies/integration: same `rcar-sysc` backend and dt-binding pattern. Risks/study notes: CPU domains are flagged `PD_CPU_NOCR`, meaning power transitions are not controlled here.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a77470-sysc.c`
Purpose: RZ/G1C/R8A77470 SYSC area map. Important symbols: `r8a77470_areas[]`, `r8a77470_sysc_info`; similar to R8A7745 with CA7 and `sgx`. Dependencies/integration: imported by `rcar-sysc` via DT match. Risks/study notes: another pure data table; pay attention to the numeric channel offsets and parent IDs.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a774a1-sysc.c`
Purpose: RZ/G2M/R8A774A1 SYSC topology description. Important symbols: `r8a774a1_areas[]`, `r8a774a1_sysc_info`; includes CA57 and CA53 clusters, A3VC/A2VC, and chained 3DG domains. Dependencies/integration: used by `rcar-sysc`; dt-binding constants define stable power-domain IDs. Risks/study notes: mixed CPU clusters plus multi-level graphics hierarchy make parent mapping more error-prone than older SoCs.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a774b1-sysc.c`
Purpose: RZ/G2N/R8A774B1 SYSC table with extra external-request mask configuration. Important symbols: `r8a774b1_areas[]`, `r8a774b1_sysc_info`, and `.extmask_offs = 0x2f8`, `.extmask_val = BIT(0)`. Dependencies/integration: core `rcar-sysc` uses extmask fields around transitions. Risks/study notes: this is one of the SoCs where external request masking is required; missing that would change transition behavior around CPU/3DG domains.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a774c0-sysc.c`
Purpose: RZ/G2E/R8A774C0 SYSC table with silicon-revision fixup. Important symbols: mutable `r8a774c0_areas[]`, revision match table `r8a774c0[]`, `r8a774c0_sysc_init()` swapping 3DG entries for ES1.0, and `r8a774c0_sysc_info` with extmask fields. Dependencies/integration: depends on `soc_device_match()` and the `rcar-sysc` optional `.init` hook. Risks/study notes: one of the few tables where runtime mutation happens; if the revision check changes, hierarchy for 3DG domains changes too.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a774e1-sysc.c`
Purpose: RZ/G2H/R8A774E1 SYSC table. Important symbols: `r8a774e1_areas[]`, `r8a774e1_sysc_info`; includes CA57/CA53 clusters, A3VP/A3VC, and a long 3DG chain through `3dg-e`, plus extmask config. Dependencies/integration: standard `rcar-sysc` data source. Risks/study notes: deep graphics chain means parent ordering is important for genpd subdomains.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7779-sysc.c`
Purpose: R-Car H1/R8A7779 SYSC table. Important symbols: `r8a7779_areas[]`, `r8a7779_sysc_info`; CPU domains use `PD_CPU_CR` rather than `PD_CPU_NOCR`, and non-CPU domains include `sgx`, `vdp`, `imp`. Dependencies/integration: special because `rcar-sysc.c` has `CONFIG_ARCH_R8A7779` CPU power-up/down helpers that search these domains. Risks/study notes: this is the only visible table where CPU CR registers are actively controlled by SYSC.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7790-sysc.c`
Purpose: R-Car H2/R8A7790 SYSC topology. Important symbols: `r8a7790_areas[]`, `r8a7790_sysc_info`; dual clusters (CA15 + CA7), `sh-4a`, `rgx`, and `imp`. Dependencies/integration: consumed by `rcar-sysc` and dt-binding IDs. Risks/study notes: more complex than single-cluster parts; both CPU cluster hierarchies must be correct.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7791-sysc.c`
Purpose: R-Car M2-W/N SYSC table. Important symbols: `r8a7791_areas[]`, `r8a7791_sysc_info`; defines CA15 cluster, `sh-4a`, and `sgx`. Dependencies/integration: `rcar-sysc.c` also aliases compatible `"renesas,r8a7793-sysc"` to this info. Risks/study notes: one data source serves two compatibles, so binding compatibility relies on identical topology.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7792-sysc.c`
Purpose: R-Car V2H/R8A7792 SYSC area definitions. Important symbols: `r8a7792_areas[]`, `r8a7792_sysc_info`; CA15 cluster plus `sgx` and `imp`. Dependencies/integration: straightforward `rcar-sysc` table. Risks/study notes: pure topology file; any mismatch is likely binding or parent-ID related.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7794-sysc.c`
Purpose: R-Car E2/R8A7794 SYSC table. Important symbols: `r8a7794_areas[]`, `r8a7794_sysc_info`; CA7 cluster, `sh-4a`, `sgx`. Dependencies/integration: standard R-Car backend integration. Risks/study notes: no quirks or extmask, so this is a good minimal example of the older table format.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7795-sysc.c`
Purpose: R-Car H3/R8A7795 SYSC table plus revision-specific quirk handling. Important symbols: mutable `r8a7795_areas[]`, `NO_EXTMASK`, revision match table `r8a7795_quirks_match[]`, `r8a7795_sysc_init()`, and mutable `r8a7795_sysc_info`. Dependencies/integration: `soc_device_match()` drives runtime change of `extmask_val`; `rcar-sysc` consumes the `.init` hook. Risks/study notes: unlike most descriptors this exported info is non-const and mutated for ES2.x chips lacking `SYSCEXTMASK`, so readers should track silicon revision behavior.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a77960-sysc.c`
Purpose: R-Car M3-W/R8A7796 SYSC table. Important symbols: `r8a77960_areas[]`, `r8a77960_sysc_info`; includes CA57/CA53 clusters, `cr7`, `a3vc`/`a2vc*`, `3dg-*`, `a3ir`, and marks `a3vc`/`a3ir` with `PD_OFF_DELAY`. Dependencies/integration: `rcar-sysc` core interprets `PD_OFF_DELAY` as a 1 µs delay before power-off requests. Risks/study notes: this file matters for the quirk flag more than raw topology.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a77961-sysc.c`
Purpose: R-Car M3-W+/R8A77961 SYSC table. Important symbols: `r8a77961_areas[]`, `r8a77961_sysc_info`; similar to R8A77960 but with fewer domains and extmask enabled. Dependencies/integration: standard R-Car backend. Risks/study notes: shares dt-binding constants from `r8a7796-sysc.h`, so naming differs from symbol names.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a77965-sysc.c`
Purpose: R-Car M3-N/R8A77965 SYSC table. Important symbols: `r8a77965_areas[]`, `r8a77965_sysc_info`; CA57, `cr7`, A3VC/A3VP/A2VC1, and `3dg-a`/`3dg-b`, with extmask enabled. Dependencies/integration: fed into `rcar-sysc`. Risks/study notes: another table where extmask support is explicit.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a77970-sysc.c`
Purpose: R-Car V3M/R8A77970 SYSC table. Important symbols: `r8a77970_areas[]`, `r8a77970_sysc_info`; CA53 cluster plus `a3ir` parent for several `a2*` accelerator/display domains, and extmask at `0x1b0`. Dependencies/integration: used by `rcar-sysc` to create a deeper non-CPU subdomain tree. Risks/study notes: different extmask offset from many Gen3 parts; subdomain fan-out is the main topology feature.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a77980-sysc.c`
Purpose: R-Car V3H/R8A77980 SYSC table. Important symbols: `r8a77980_areas[]`, `r8a77980_sysc_info`; CA53 cluster, `cr7`, large `a3ir` subtree with many `a2ir*`, `a2sc*`, `a2dp*`, `a2cn`, plus `a3vip*`. Dependencies/integration: standard R-Car backend with extmask at `0x138`. Risks/study notes: domain count is much larger; parent mapping accuracy matters more than register logic.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a77990-sysc.c`
Purpose: R-Car E3/R8A77990 SYSC table with ES1.0 hierarchy fixup. Important symbols: mutable `r8a77990_areas[]`, revision match table `r8a77990[]`, `r8a77990_sysc_init()` swapping 3DG entries for ES1.0, and `r8a77990_sysc_info` with extmask. Dependencies/integration: relies on the `.init` hook and `soc_device_match()`. Risks/study notes: same pattern as R8A774C0; study if you need examples of revision-dependent domain topology correction.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a77995-sysc.c`
Purpose: R-Car D3/R8A77995 minimal SYSC table. Important symbols: `r8a77995_areas[]`, `r8a77995_sysc_info`; only always-on, CA53 SCU, and CA53 CPU0. Dependencies/integration: simple `rcar-sysc` descriptor. Risks/study notes: smallest Gen3 example in this subset.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a779a0-sysc.c`
Purpose: R-Car V3U/R8A779A0 Gen4 SYSC topology table. Important symbols: `r8a779a0_areas[]` uses `struct rcar_gen4_sysc_area`, and `r8a779a0_sysc_info`; describes multi-cluster CPU hierarchy (`a3e*`/`a2e*d*`/`a1e*d*c*`) plus graphics, video, ISP, IR, CNN, DSP domains. Dependencies/integration: consumed by `rcar-gen4-sysc.c`, not the older `rcar-sysc` backend. Risks/study notes: Gen4 areas use `pdr`/parent/flags only, so compare this schema against older `chan_offs`/`isr_bit` tables.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a779f0-sysc.c`
Purpose: R-Car S4-8/R8A779F0 Gen4 SYSC area table. Important symbols: `r8a779f0_areas[]`, `r8a779f0_sysc_info`; only always-on plus CPU-cluster hierarchy entries. Dependencies/integration: `rcar-gen4-sysc` backend via DT match. Risks/study notes: compact Gen4 example focused on CPU domain layering.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a779g0-sysc.c`
Purpose: R-Car V4H/R8A779G0 Gen4 SYSC topology. Important symbols: `r8a779g0_areas[]`, `r8a779g0_sysc_info`; one CPU subtree plus many accelerator/media domains under `a3ir`, and graphics hierarchy `a33dga` -> `a23dgb`. Dependencies/integration: standard Gen4 backend table. Risks/study notes: good example of non-CPU Gen4 domain fan-out.

## `sources/bpf-next/drivers/pmdomain/renesas/r8a779h0-sysc.c`
Purpose: R-Car V4M/R8A779H0 Gen4 SYSC topology. Important symbols: `r8a779h0_areas[]`, `r8a779h0_sysc_info`; root `c4`, CPU and coprocessor/accelerator domains, plus PCI and PHY subdomain. Dependencies/integration: DT binding header differs (`renesas,r8a779h0-sysc.h`), then normal `rcar-gen4-sysc` consumption. Risks/study notes: many domains are attached to `c4` instead of always-on, so root-parent interpretation matters.

## `sources/bpf-next/drivers/pmdomain/renesas/rcar-gen4-sysc.c`
Purpose: shared Gen4 Renesas SYSC implementation that maps hardware power domains to generic PM domains and executes power on/off sequences through SYSC registers. Important symbols: low-level helpers `rcar_gen4_sysc_pwr_on_off()`, `rcar_gen4_sysc_power()`, `clear_irq_flags()`, domain wrapper `struct rcar_gen4_sysc_pd`, setup path `rcar_gen4_sysc_pd_setup()`, match table `rcar_gen4_sysc_matches[]`, and `postcore_initcall(rcar_gen4_sysc_pd_init)`. Dependencies/integration: MMIO via `of_iomap`, spinlock-protected register access, polling helpers, CPG/MSSR attach hooks, `simple_qos_governor`, and SoC info objects from `rcar-gen4-sysc.h`. Risks/study notes: transition logic relies on masked-but-enabled interrupts and retrying `PDRESR_ERR`; `PD_CPU`/`PD_SCU`/`PD_NO_CR` flags control whether domains are actually managed or forced always-on.

## `sources/bpf-next/drivers/pmdomain/renesas/rcar-gen4-sysc.h`
Purpose: shared declarations for Gen4 Renesas SYSC tables. Important symbols/configuration: power-domain flags (`PD_CPU`, `PD_SCU`, `PD_NO_CR`, derived macros), `struct rcar_gen4_sysc_area`, `struct rcar_gen4_sysc_info`, and extern declarations for SoC info objects. Dependencies/integration: included by Gen4 SoC table files and `rcar-gen4-sysc.c`. Risks/study notes: the area schema is intentionally simpler than Gen2/3; understanding the flag semantics is enough to read the table files.

## `sources/bpf-next/drivers/pmdomain/renesas/rcar-sysc.c`
Purpose: shared Renesas R-Car Gen2/Gen3 SYSC backend implementing power transitions, domain registration, subdomain hierarchy, optional extmask handling, and R8A7779 CPU helpers. Important symbols: register definitions, `struct rcar_sysc_pd`, `rcar_sysc_power()`, `rcar_sysc_pd_setup()`, DT match table `rcar_sysc_matches[]`, two-stage init (`early_initcall` for domain build and `postcore_initcall` for provider registration), and `rcar_sysc_power_{down,up}_cpu()` under `CONFIG_ARCH_R8A7779`. Dependencies/integration: `of_iomap`, poll helpers, spinlock, CPG MSTP/MSSR clock-domain attach, SoC info from `rcar-sysc.h`, and optional `SYSCEXTMASK` usage. Risks/study notes: pay attention to split initialization timing, mutable global `rcar_sysc_onecell_np`, and flag-driven behavior (`PD_OFF_DELAY`, `PD_CPU_NOCR`, extmask quirks).

## `sources/bpf-next/drivers/pmdomain/renesas/rcar-sysc.h`
Purpose: common declarations for Gen2/Gen3 Renesas SYSC tables and backend. Important symbols/configuration: power-domain flags including `PD_OFF_DELAY`, `struct rcar_sysc_area` with `chan_offs`/`chan_bit`/`isr_bit`, `struct rcar_sysc_info` with optional `.init` and extmask fields, and extern declarations for all SoC info objects. Dependencies/integration: consumed by all non-Gen4 Renesas table files and `rcar-sysc.c`. Risks/study notes: this header defines the table ABI; wrong flag or bit-field values in SoC descriptors translate directly into runtime power sequencing bugs.

## `sources/bpf-next/drivers/pmdomain/renesas/rmobile-sysc.c`
Purpose: older Renesas Mobile/ux-style hierarchical PM-domain builder that discovers `pm-domains` nodes from DT and creates generic PM domains dynamically. Important symbols: `struct rmobile_pm_domain`, power handlers `rmobile_pd_power_down()`/`__rmobile_pd_power_up()`, special-domain classification (`PD_CPU`, `PD_CONSOLE`, `PD_DEBUG`, `PD_MEMCTL`), `get_special_pds()`, recursive `rmobile_add_pm_domains()`, and `postcore_initcall(rmobile_init_pm_domains)`. Dependencies/integration: uses DT child hierarchy rather than per-SoC static tables, CPG MSTP PM clock attach, console state, special compatible matching, and generic PM-domain providers per child node. Risks/study notes: actual regulator gating is implicit in register writes only; special-domain classification by scanning other DT nodes is unusual and central to understanding why some domains become always-on.

## `sources/bpf-next/drivers/pmdomain/rockchip/Kconfig`
Purpose: enables the Rockchip generic PM-domain driver. Important symbols/configuration: `CONFIG_ROCKCHIP_PM_DOMAINS` depends on `PM`, `HAVE_ARM_SMCCC_DISCOVERY`, `REGULATOR`, defaults on `ARCH_ROCKCHIP`, and selects `PM_GENERIC_DOMAINS`. Dependencies/integration: controls compilation of `pm-domains.o`. Risks/study notes: the SMCCC dependency reflects firmware coordination in the driver, not just basic MMIO control.

## `sources/bpf-next/drivers/pmdomain/rockchip/Makefile`
Purpose: build rule for the Rockchip PM-domain implementation. Important symbols/configuration: `obj-$(CONFIG_ROCKCHIP_PM_DOMAINS) += pm-domains.o`. Dependencies/integration: ties the Kconfig symbol to the single source file. Risks/study notes: none beyond standard build wiring.

## `sources/bpf-next/drivers/pmdomain/rockchip/pm-domains.c`
Purpose: large generic Rockchip PMU power-domain framework supporting many SoCs, QoS save/restore, clock/regulator handling, idle requests, firmware coordination, and hierarchical genpd registration from DT. Important symbols: `struct rockchip_domain_info`, `struct rockchip_pmu_info`, `struct rockchip_pm_domain`, transition helpers such as `rockchip_pmu_set_idle_request()`, `rockchip_do_pmu_set_power_domain()`, `rockchip_pd_power()`, exported DMC coordination hooks `rockchip_pmu_block()`/`_unblock()`, DT/domain construction in `rockchip_pm_add_one_domain()`/`rockchip_pm_add_subdomain()`, and the many SoC-specific `*_pm_domains[]`/`*_pmu` tables. Dependencies/integration: syscon/regmap parent, clocks, optional regulators, PM QoS regmaps from `pm_qos` phandles, ARM SMCCC firmware calls for sleep PD config, onecell provider/subdomains, and extensive dt-binding power-domain IDs. Risks/study notes: this file mixes several generations of PMU semantics through macros and per-SoC offsets; the main study axis is the transition pipeline (enable clocks, ungate, save QoS, idle request, power toggle, restore QoS) and how `domain_info` fields change across SoCs.

## `sources/bpf-next/drivers/pmdomain/samsung/Kconfig`
Purpose: build-time gate for Samsung Exynos PM-domain support. Important symbols/configuration: `CONFIG_EXYNOS_PM_DOMAINS` depends on `(ARCH_EXYNOS && PM_GENERIC_DOMAINS) || COMPILE_TEST`. Dependencies/integration: enables `exynos-pm-domains.o`. Risks/study notes: minimal configuration-only file.

## `sources/bpf-next/drivers/pmdomain/samsung/Makefile`
Purpose: build rule for Samsung PM-domain support. Important symbols/configuration: `obj-$(CONFIG_EXYNOS_PM_DOMAINS) += exynos-pm-domains.o`. Dependencies/integration: standard Kbuild glue. Risks/study notes: none.

## `sources/bpf-next/drivers/pmdomain/samsung/exynos-pm-domains.c`
Purpose: Exynos generic PM-domain driver wrapping simple local-power control/status registers into genpd objects. Important symbols: `struct exynos_pm_domain`, `struct exynos_pm_domain_config`, common power routine `exynos_pd_power()`, per-compatible configs `exynos4210_cfg` and `exynos5433_cfg`, `exynos_get_domain_name()`, and `exynos_pd_probe()`. Dependencies/integration: DT match provides per-SoC `local_pwr_cfg`, MMIO at node resource 0, genpd simple provider registration, optional parent-child subdomain linkage via `power-domains` phandle, and runtime PM enablement. Risks/study notes: power transition logic is intentionally simple but timeout-based; the Exynos4210 boot quirk forcibly powers domains off during probe on ARM builds.

## `sources/bpf-next/drivers/pmdomain/st/Kconfig`
Purpose: enables the ST-Ericsson UX500 PM-domain provider. Important symbols/configuration: `CONFIG_UX500_PM_DOMAIN`, default on `ARCH_U8500`, `COMPILE_TEST` capable. Dependencies/integration: controls compilation of `ste-ux500-pm-domain.o`. Risks/study notes: simple config switch only.

## `sources/bpf-next/drivers/pmdomain/st/Makefile`
Purpose: build rule for the UX500 PM-domain driver. Important symbols/configuration: `obj-$(CONFIG_UX500_PM_DOMAIN) += ste-ux500-pm-domain.o`. Dependencies/integration: standard Kbuild entry. Risks/study notes: none.

## `sources/bpf-next/drivers/pmdomain/st/ste-ux500-pm-domain.c`
Purpose: minimal ST-Ericsson UX500 genpd provider exposing a static VAPE domain array to DT clients. Important symbols: stub power callbacks `pd_power_on()`/`pd_power_off()`, static domain `ux500_pm_domain_vape`, `ux500_pm_domains[]`, and `ux500_pm_domains_probe()`. Dependencies/integration: depends on `dt-bindings/arm/ux500_pm_domains.h`, registers a onecell provider for compatible `"stericsson,ux500-pm-domains"`, and initializes each static domain with `pm_genpd_init()`. Risks/study notes: actual regulator gating is not implemented here; comments explicitly push context save/restore and effective power handling into attached drivers/subsystems.

## `sources/bpf-next/drivers/pmdomain/starfive/Kconfig`
Purpose: build-time option for StarFive JH71XX PMU power-domain support. Important symbols/configuration: `CONFIG_JH71XX_PMU` depends on `PM`, `ARCH_STARFIVE || COMPILE_TEST`, defaults on `ARCH_STARFIVE`, and selects `PM_GENERIC_DOMAINS`. Dependencies/integration: enables `jh71xx-pmu.o`. Risks/study notes: configuration is straightforward.

## `sources/bpf-next/drivers/pmdomain/starfive/Makefile`
Purpose: build rule for the StarFive PMU driver. Important symbols/configuration: `obj-$(CONFIG_JH71XX_PMU) += jh71xx-pmu.o`. Dependencies/integration: standard Kbuild hook. Risks/study notes: none.

## `sources/bpf-next/drivers/pmdomain/starfive/jh71xx-pmu.c`
Purpose: StarFive JH71XX PMU driver implementing power-domain control for JH7110 main PMU and AON PMU/syscon blocks. Important symbols: `struct jh71xx_pmu_match_data`, `struct jh71xx_pmu_dev`, state helpers `jh71xx_pmu_get_state()`/`jh71xx_pmu_set_state()`, JH7110 sequence-based control in `jh7110_pmu_set_state()`, AON bitmap control in `jh7110_aon_pmu_set_state()`, IRQ support via `jh7110_pmu_parse_irq()` and `jh71xx_pmu_interrupt()`, and domain arrays `jh7110_power_domains[]`/`jh7110_aon_power_domains[]`. Dependencies/integration: MMIO platform resource, onecell genpd provider, dt-binding IDs for domain enumeration, optional IRQ for PMU fault/status reporting, and spinlock-protected register sequences. Risks/study notes: the main PMU uses a strict “write domain mask then software encourage magic sequence” protocol; timeout/error reporting is limited to polling `CURR_POWER_MODE`, so hardware sequencing details are the main thing to study.

## `sources/bpf-next/drivers/pmdomain/sunxi/Kconfig`
Purpose: build-time options for three Allwinner power-domain drivers. Important symbols/configuration: `SUN20I_PPU`, `SUN50I_H6_PRCM_PPU`, and `SUN55I_PCK600`, each depending on `PM` and `ARCH_SUNXI || COMPILE_TEST`, with `PM_GENERIC_DOMAINS` selected where needed. Dependencies/integration: each option maps to a separate object in the Makefile. Risks/study notes: only `SUN20I_PPU` source is present in this subset, but the Kconfig shows the directory is multi-driver.

## `sources/bpf-next/drivers/pmdomain/sunxi/Makefile`
Purpose: build rules for Allwinner PM-domain drivers in this directory. Important symbols/configuration: object mappings for `sun20i-ppu.o`, `sun50i-h6-prcm-ppu.o`, and `sun55i-pck600.o`. Dependencies/integration: controlled by the Kconfig symbols above. Risks/study notes: standard build wiring only.

## `sources/bpf-next/drivers/pmdomain/sunxi/sun20i-ppu.c`
Purpose: Allwinner PPU-based power-domain provider for D1/V853/A523-style controllers, exposing a fixed onecell domain list per compatible. Important symbols: `struct sun20i_ppu_desc`, `struct sun20i_ppu_pd`, state helpers `sun20i_ppu_pd_is_on()` and `sun20i_ppu_pd_set_power()`, probe-time domain creation in `sun20i_ppu_probe()`, and per-compatible name tables/descriptors. Dependencies/integration: platform MMIO resource, enabled clock, reset deassert, onecell genpd provider, and DT match data selecting domain count/names. Risks/study notes: the controller interface is simple but stateful: code waits for idle, writes `PD_COMMAND_REG`, polls `PD_STATUS_REG`, then clears completion by writing the status value back.
