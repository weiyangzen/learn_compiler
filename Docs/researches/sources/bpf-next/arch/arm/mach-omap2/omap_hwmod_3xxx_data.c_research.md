# Research: sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_3xxx_data.c

Source group: `group-000704-b6b8cd4d96cd`
Grouped report: `Docs/researches/groups/group-000704-b6b8cd4d96cd_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_3xxx_data.c`
- Purpose: large OMAP3 family description file covering common 3xxx modules, variant-specific modules/links, and revision-gated registration logic in `omap3xxx_hwmod_init()`.
- Important symbols: SoC-family bus modules (`omap3xxx_l3_main_hwmod`, `omap3xxx_l4_*`), many class templates (`omap3xxx_timer_hwmod_class`, `omap3xxx_gpio_hwmod_class`, `omap34xx_mmc_class`, `omap3xxx_usb_host_hs_hwmod_class`, `omap3xxx_ssi_hwmod_class`), variant instances (`omap3430es1_dss_core_hwmod`, `omap36xx_uart4_hwmod`, `am35xx_emac_hwmod`), and the link arrays partitioned by common/family/revision (`omap3xxx_hwmod_ocp_ifs`, `omap34xx_hwmod_ocp_ifs`, `omap3430es2plus_hwmod_ocp_ifs`, etc.).
- Dependencies: extensive use of shared hwmod classes, OMAP3 CM/PRM register bit headers, platform-data structs for I2C/HSMMC/SmartReflex, DT helpers for secure-IP gating, and watchdog/I2C reset hooks.
- Integration role: this is both a declarative inventory and a selector. `omap3xxx_hwmod_init()` chooses which link tables to register based on `omap_rev()` and whether DT suggests secure IP blocks like SHAM are usable.
- Risks: variant handling is complex and order-sensitive. DSS links are intentionally registered last because other ordering can reset display blocks in unsafe states. Several errata workarounds are embedded as hwmod flags (`USBHOST`, watchdog, AM35xx UART4 softreset dependency, MMC pre-ES3 quirks), so misclassification by silicon revision would produce real runtime bugs.
- Study notes: this file is the best example of hwmod’s dual role as hardware description plus policy database. Trace the revision-specific arrays and per-module flags first; that explains most nontrivial behavior without needing the rest of the tree.
