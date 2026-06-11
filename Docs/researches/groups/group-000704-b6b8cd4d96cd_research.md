## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod.c`
- Purpose: core OMAP hwmod runtime and boot-time orchestration. It registers hwmods/OCP links, resolves clocks and DT resources, manages module state transitions (`REGISTERED` → `CLKS_INITED` → `INITIALIZED` → `ENABLED`/`IDLE`/`DISABLED`), and bridges legacy hwmod data with newer `ti-sysc` module descriptions.
- Important symbols: `soc_ops` abstracts SoC-specific PRCM/reset behavior; `omap_hwmod_list` and `clkctrl_providers` are the main global registries; `_enable/_idle/_shutdown/_reset` are the central lifecycle paths; `_update_sysc_cache`, `_enable_sysc`, `_idle_sysc`, `_shutdown_sysc` implement OCP `SYSCONFIG` programming; `_init_mpu_rt_base` and `omap_hwmod_parse_module_range` map register access from DT; `omap_hwmod_init_module()` is the dynamic `ti-sysc` entrypoint.
- Dependencies: Linux clock framework (`clk_get`, `clk_prepare`, `clk_enable`), OF/DT APIs, memblock during early boot, OMAP clockdomain/powerdomain/PRM/CM helpers, and reset helpers from platform-specific files such as `i2c.h`, `mmc.h`, `hdq1w.h`, `wd_timer.h`.
- Integration role: this is the convergence point between static SoC data files, DT `ti,hwmods` / `ti,clkctrl` descriptions, and runtime PM-style module control used indirectly by `omap_device` and drivers.
- Risks: much behavior depends on correct flags/class metadata; many operations only warn on mismatches or missing pieces and continue. Iteration helpers like `omap_hwmod_for_each()` do not actually take `list_lock`, so callers rely on boot-time/static usage. Reset/idle sequencing is hardware-sensitive and mixes cached `SYSCONFIG`, direct PRCM control, and optional clocks, making regressions easy if flags are wrong.
- Study notes: `omap_hwmod_init_module()` has two distinct paths: existing statically-described hwmods are checked for consistency, while dynamically-created ones are allocated via `omap_hwmod_allocate_module()`. OMAP4+ can switch from direct PRCM modulemode control to clock-framework-managed `clkctrl` via `_lookup_clkctrl_clk()` and `HWMOD_OMAP4_CLKFWK_CLKCTR_CLOCK`.

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod.h`
- Purpose: public/private schema for hwmod descriptions. It defines capability flags, idle/reset semantics, per-SoC PRCM metadata, OCP interface records, and exported APIs used by SoC data files and the hwmod core.
- Important symbols: `struct omap_hwmod`, `struct omap_hwmod_class`, `struct omap_hwmod_class_sysconfig`, `struct omap_hwmod_ocp_if`, `struct omap_hwmod_rst_info`, `struct omap_hwmod_opt_clk`; state constants `_HWMOD_STATE_*`; behavioral flags like `HWMOD_SWSUP_SIDLE`, `HWMOD_CONTROL_OPT_CLKS_IN_RESET`, `HWMOD_NO_IDLE`, `HWMOD_CLKDM_NOAUTO`; sysconfig capability bits `SYSC_HAS_*`.
- Dependencies: Linux list/spinlock/ioport types plus external `sysc_regbits`, clockdomain, clk, and DT-facing declarations. Header also exposes SoC init entrypoints such as `omap2420_hwmod_init()` and `omap3xxx_hwmod_init()`.
- Integration role: all static platform data files populate these structures; `omap_hwmod.c` consumes them to drive reset, idle, clock, and mapping logic.
- Risks: the API surface mixes policy flags, hardware capability flags, and core-internal flags in one structure set, so incorrect flag combinations can silently alter lifecycle behavior. Some comments explicitly mark fields/mechanisms as deprecated or temporary (`parent_hwmod`, setup-time flags).
- Study notes: `idlemodes` pack master/slave policies into one byte using `MASTER_STANDBY_SHIFT` and `SLAVE_IDLE_SHIFT`; OMAP2/3 and OMAP4 PRCM data are split into separate union members, which is why `soc_ops` in the C file is necessary.

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2420_data.c`
- Purpose: OMAP2420-specific hwmod inventory and connectivity table. It instantiates module records, class/sysconfig templates where needed, and the OCP link array passed to `omap_hwmod_register_links()`.
- Important symbols: module instances such as `omap2420_iva_hwmod`, `omap2420_dsp_hwmod`, `omap2420_i2c1_hwmod`, `omap2420_msdi1_hwmod`; shared class templates like `i2c_class`, `omap2420_msdi_hwmod_class`; final manifest `omap2420_hwmod_ocp_ifs[]`.
- Dependencies: common OMAP2 interconnect/IP-block data from `l3_2xxx.h`, `l4_2xxx.h`, `omap_hwmod_common_data.h`; peripheral reset helpers from `i2c.h`, `mmc.h`, `wd_timer.h`; register bit macros from `cm-regbits-24xx.h` and `prm-regbits-24xx.h`.
- Integration role: supplies the SoC-local layer above the generic hwmod core, wiring OMAP2420 clocks/PRCM offsets and link topology into the common lifecycle engine.
- Risks: several modules rely on quirks/flags rather than generic handling, e.g. `HWMOD_BLOCK_WFI` for `i2c1`, `HWMOD_16BIT_REG` for I2C/MSDI, and `OCPIF_SWSUP_IDLE` on `hdq1w`. Incorrect link ordering or missing OCP interfaces would prevent core registration/setup.
- Study notes: this file is mostly declarative. The important thing to trace is how each `main_clk`, `prcm.omap2.*`, and link `.clk/.user/.flags` entry feeds core behaviors in `omap_hwmod.c`.

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2430_data.c`
- Purpose: OMAP2430-specific module catalog and interconnect registration, similar to the 2420 file but with 2430-only peripherals and revised class metadata.
- Important symbols: `omap2430_usbhsotg_hwmod` with `usbotg_class`, `omap2430_mmc{1,2}_hwmod`, `omap2430_mcspi3_hwmod`, `omap2430_gpio5_hwmod`; OCP link table `omap2430_hwmod_ocp_ifs[]`.
- Dependencies: common OMAP2 data plus `soc.h` for runtime chip checks, HSMMC/I2C platform-data headers, and register macros from 24xx CM/PRM headers.
- Integration role: binds 2430-specific PRCM offsets, sysconfig layouts, and special peripheral policies into the shared hwmod framework.
- Risks: USB OTG explicitly opts out of generic smart-idle/standby (`HWMOD_NO_OCP_AUTOIDLE | HWMOD_SWSUP_SIDLE | HWMOD_SWSUP_MSTANDBY`) because of silicon errata; MMC and GPIO rely on `HWMOD_CONTROL_OPT_CLKS_IN_RESET`, so reset correctness depends on optional clock metadata being right.
- Study notes: unlike 2420, this file introduces more class-local `sysc` descriptions with idlemodes encoded up front. It is a good example of how hwmod data captures errata workarounds declaratively.

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2xxx_3xxx_ipblock_data.c`
- Purpose: shared OMAP2/OMAP3 class definitions for common IP types rather than SoC instances.
- Important symbols: `omap2_uart_class`, `omap2_venc_hwmod_class`, base bus classes `l3_hwmod_class`, `l4_hwmod_class`, `mpu_hwmod_class`, `iva_hwmod_class`, and `omap2_hdq1w_class`.
- Dependencies: reset hook `omap_hdq1w_reset` from `hdq1w.h`, common sysconfig layouts from `omap_hwmod_common_data.h`, DMA headers included for surrounding platform context.
- Integration role: later SoC-specific files reuse these class objects when instantiating actual hwmods, avoiding duplicated `sysc` templates for UART/HDQ/base buses.
- Risks: these shared class objects are mutable at runtime through the hwmod core in some paths; if a later path duplicates or replaces a class pointer inconsistently, behavior may diverge across SoCs.
- Study notes: this file is short but structurally important because it separates “what kind of IP block this is” from “where this instance lives and how it is clocked.”

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2xxx_interconnect_data.c`
- Purpose: common OMAP2xxx OCP interconnect definitions linking generic IP blocks and buses.
- Important symbols: exported `struct omap_hwmod_ocp_if` records such as `omap2xxx_l3_main__l4_core`, `omap2xxx_mpu__l3_main`, `omap2_l4_core__uart{1,2,3}`, timer links, DSS links, RNG/SHAM/AES links.
- Dependencies: shared bus/IP instances from `l3_2xxx.h`, `l4_2xxx.h`, `omap_hwmod_common_data.h`, plus firewall constants.
- Integration role: SoC-specific init files append these common links into their manifest arrays, so the hwmod core sees one connected topology instead of isolated module records.
- Risks: several links carry firewall metadata or `OCPIF_SWSUP_IDLE`; those flags are not passive documentation, they affect clock-idle handling in the core. A wrong `user` mask would also distort sleep-dependency management.
- Study notes: link direction matters. Most records model initiator/master to target/slave, but some higher-level behavior in `omap_hwmod.c` only cares about slave-side registration and MPU reachability.

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2xxx_ipblock_data.c`
- Purpose: generic OMAP2xxx IP block instances and their class/sysconfig templates, covering timers, watchdog, GPIO, UART, DSS pieces, McSPI, GPMC, RNG, SHAM, AES, and core buses.
- Important symbols: common classes like `omap2xxx_timer_hwmod_class`, `omap2xxx_wd_timer_hwmod_class`, `omap2xxx_gpio_hwmod_class`, `omap2xxx_mcspi_class`; instantiated modules such as `omap2xxx_timer3`..`timer12`, `omap2xxx_uart1`..`uart3`, `omap2xxx_dss_*`, `omap2xxx_gpmc_hwmod`, `omap2xxx_rng_hwmod`.
- Dependencies: `omap_hwmod_common_data.h` for shared class bits and DSS device attributes, 24xx CM/PRM bit definitions, watchdog reset/disable helpers.
- Integration role: serves as the reusable base layer consumed by both 2420 and 2430 SoC manifests; SoC-local files mostly add missing peripherals plus OCP links to these common module objects.
- Risks: multiple modules depend on quirks encoded in flags rather than code, e.g. `HWMOD_SET_DEFAULT_CLOCKACT`, `HWMOD_INIT_NO_RESET` on RNG, `HWMOD_CONTROL_OPT_CLKS_IN_RESET` on DSS/GPIO. UART debug flags are compile-time configuration dependent and change early boot reset/idle behavior.
- Study notes: this file shows the pattern for “instance data”: `main_clk`, `prcm.omap2` register metadata, optional clocks, and class pointer are sufficient for the hwmod core to perform most lifecycle work.

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_3xxx_data.c`
- Purpose: large OMAP3 family description file covering common 3xxx modules, variant-specific modules/links, and revision-gated registration logic in `omap3xxx_hwmod_init()`.
- Important symbols: SoC-family bus modules (`omap3xxx_l3_main_hwmod`, `omap3xxx_l4_*`), many class templates (`omap3xxx_timer_hwmod_class`, `omap3xxx_gpio_hwmod_class`, `omap34xx_mmc_class`, `omap3xxx_usb_host_hs_hwmod_class`, `omap3xxx_ssi_hwmod_class`), variant instances (`omap3430es1_dss_core_hwmod`, `omap36xx_uart4_hwmod`, `am35xx_emac_hwmod`), and the link arrays partitioned by common/family/revision (`omap3xxx_hwmod_ocp_ifs`, `omap34xx_hwmod_ocp_ifs`, `omap3430es2plus_hwmod_ocp_ifs`, etc.).
- Dependencies: extensive use of shared hwmod classes, OMAP3 CM/PRM register bit headers, platform-data structs for I2C/HSMMC/SmartReflex, DT helpers for secure-IP gating, and watchdog/I2C reset hooks.
- Integration role: this is both a declarative inventory and a selector. `omap3xxx_hwmod_init()` chooses which link tables to register based on `omap_rev()` and whether DT suggests secure IP blocks like SHAM are usable.
- Risks: variant handling is complex and order-sensitive. DSS links are intentionally registered last because other ordering can reset display blocks in unsafe states. Several errata workarounds are embedded as hwmod flags (`USBHOST`, watchdog, AM35xx UART4 softreset dependency, MMC pre-ES3 quirks), so misclassification by silicon revision would produce real runtime bugs.
- Study notes: this file is the best example of hwmod’s dual role as hardware description plus policy database. Trace the revision-specific arrays and per-module flags first; that explains most nontrivial behavior without needing the rest of the tree.
