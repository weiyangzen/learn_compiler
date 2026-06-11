## `sources/bpf-next/arch/arm/mach-omap2/prcm-common.h`
- Purpose: shared OMAP2/3/4+ PRCM/PRM/CM constants and core types. It centralizes module offsets (`OCP_MOD`, `MPU_MOD`, `CORE_MOD`, etc.), per-SoC instance offsets, shared enable/status bit definitions, timeout helpers, and common init/IRQ metadata structs.
- Important symbols: `omap_test_timeout()` is the common busy-wait primitive used by reset and wakeup paths; `struct omap_prcm_irq_setup` describes chained PRCM IRQ handling; `struct omap_prcm_init_data` carries per-block init metadata from DT/iomap setup into SoC-specific init code.
- Dependencies/integration: included broadly by PRM/CM/PRCM code; relies on `udelay()` and Linux types when not assembling. The exported APIs (`omap_prcm_register_chain_handler`, `omap_prcm_event_to_irq`, suspend hooks) are implemented in `prm_common.c`.
- Risks/study notes: this header mixes generations heavily, including negative module offsets (`OMAP3430_IVA2_MOD`) and repeated bit naming patterns across families; misuse of the wrong SoC mask/offset is easy and would silently hit wrong registers.

## `sources/bpf-next/arch/arm/mach-omap2/prcm43xx.h`
- Purpose: AM43xx PRM/CM address layout definitions: partition IDs, PRM/CM instances, clockdomain offsets, and a few key clockctrl offsets.
- Important symbols: `AM43XX_PRM_DEVICE_INST`, `AM43XX_PRM_IO_PMCTRL_OFFSET`, `AM43XX_CM_PER_EMIF_CLKCTRL_OFFSET`; these are referenced by AM43xx PRM init and suspend assembly.
- Dependencies/integration: used from `prm44xx.c` and `sleep43xx.S` to adapt the OMAP4-style PRM code to AM43xx register placement.
- Risks/study notes: this file is layout-only; correctness depends entirely on consumers pairing the right instance base with the right offset.

## `sources/bpf-next/arch/arm/mach-omap2/prcm44xx.h`
- Purpose: declares PRCM partition IDs for OMAP4/OMAP5/DRA7 and exposes the common maximum partition count.
- Important symbols: `OMAP4430_*_PARTITION`, `OMAP54XX_*_PARTITION`, `DRA7XX_*_PARTITION`, `OMAP4_MAX_PRCM_PARTITIONS`.
- Dependencies/integration: `prminst44xx.c` sizes `_prm_bases` from `OMAP4_MAX_PRCM_PARTITIONS` and indexes it with these IDs.
- Risks/study notes: partition numbers are ABI-like internal IDs; bad `.prcm_partition` metadata would redirect register accesses into the wrong base array slot.

## `sources/bpf-next/arch/arm/mach-omap2/prcm_mpu44xx.c`
- Purpose: minimal low-level accessor implementation for the OMAP4 PRCM_MPU block plus early base installation.
- Important symbols: global `prcm_mpu_base`; `omap4_prcm_mpu_read_inst_reg()` / `omap4_prcm_mpu_write_inst_reg()`; `omap2_set_globals_prcm_mpu()` initializes the mapped base for early users.
- Dependencies/integration: uses `OMAP44XX_PRCM_MPU_REGADDR()` from `prcm_mpu44xx.h`; `prminst44xx.c` later copies `prcm_mpu_base` into the partition-base table.
- Risks/study notes: no range checking; all safety depends on correct `inst`/`reg` selection and prior base setup.

## `sources/bpf-next/arch/arm/mach-omap2/prcm_mpu44xx.h`
- Purpose: OMAP4430 PRCM_MPU register map and address macros for CPU0/CPU1 local PRCM.
- Important symbols: `OMAP4430_PRCM_MPU_BASE`, `OMAP44XX_PRCM_MPU_REGADDR()`, instance offsets (`*_CPU0_INST`, `*_CPU1_INST`), and named register addresses like `OMAP4430_PM_CPU0_PWRSTCTRL`.
- Dependencies/integration: included by PRCM_MPU access code and by PRM instance code that treats PRCM_MPU as another partition.
- Risks/study notes: generated header with naming inconsistencies noted in comments; it exposes both offset macros and fully formed virtual addresses, so consumers need to use the right form.

## `sources/bpf-next/arch/arm/mach-omap2/prcm_mpu54xx.h`
- Purpose: OMAP54xx PRCM_MPU register map, mirroring the OMAP4 pattern but with split PRM/CM instances per CPU cluster.
- Important symbols: `OMAP54XX_PRCM_MPU_REGADDR()`, `*_PRM_C0_INST`, `*_CM_C0_INST`, `*_PRM_C1_INST`, `*_CM_C1_INST`, and CPU clkctrl offsets.
- Dependencies/integration: shares prototypes via `prcm_mpu_44xx_54xx.h`; intended for later PRCM_MPU consumers that need OMAP5-specific offsets.
- Risks/study notes: only one fully resolved register address macro is provided for each CPU clkctrl; most other entries are offsets, so consumer patterns are not uniform.

## `sources/bpf-next/arch/arm/mach-omap2/prcm_mpu7xx.h`
- Purpose: DRA7xx PRCM_MPU register map, structurally similar to OMAP54xx.
- Important symbols: `DRA7XX_PRCM_MPU_BASE`, instance offsets for device/PRM/CM C0/C1, and CPU clkctrl offsets.
- Dependencies/integration: meant to plug into the same PRCM_MPU access model as OMAP4/5.
- Risks/study notes: the header defines `DRA7XX_PRCM_MPU_REGADDR()` but later uses `DRA7XX_MPU_PRCM_REGADDR(...)` in two macros; that visible name mismatch looks like a likely bug in the generated header.

## `sources/bpf-next/arch/arm/mach-omap2/prcm_mpu_44xx_54xx.h`
- Purpose: shared PRCM_MPU API surface for OMAP4/5-family code.
- Important symbols: exported `prcm_mpu_base`, register read/write helpers, and `omap2_set_globals_prcm_mpu()`.
- Dependencies/integration: bridges generated register-map headers and the implementation in `prcm_mpu44xx.c`.
- Risks/study notes: very thin wrapper; correctness depends on the platform having installed `prcm_mpu_base` before use.

## `sources/bpf-next/arch/arm/mach-omap2/prm-regbits-24xx.h`
- Purpose: OMAP24xx-specific PRM bitfield definitions for reset, voltage, clockout, and wake dependency handling.
- Important symbols: `OMAP24XX_FORCESTATE_MASK`, `OMAP24XX_AUTOIDLE_MASK`, reset-source shifts like `OMAP24XX_EXTWMPU_RST_SHIFT`, and `OMAP2430_PM_WKDEP_MPU_EN_MDM_SHIFT`.
- Dependencies/integration: consumed by OMAP2 PRM logic (`prm2xxx.c`, `prm2xxx_3xxx.c`) for reset-source decoding and powerdomain control.
- Risks/study notes: bit naming is hardware-specific and occasionally diverges from later-family conventions; mixing with generic `OMAP_*` masks would be easy to get wrong.

## `sources/bpf-next/arch/arm/mach-omap2/prm-regbits-33xx.h`
- Purpose: AM33xx PRM register-bit definitions for power state, memory bank state, logic retention, and global reset control.
- Important symbols: `AM33XX_LASTPOWERSTATEENTERED_MASK`, `AM33XX_LOWPOWERSTATECHANGE_MASK`, `AM33XX_LOGICSTATEST_MASK`, and the various `*_MEM_*` masks used by powerdomain ops.
- Dependencies/integration: used heavily by `prm33xx.c` powerdomain methods and reset code.
- Risks/study notes: bank/state masks are per-domain and not universally applicable; consumers must combine them with `powerdomain` metadata rather than hardcoding assumptions.

## `sources/bpf-next/arch/arm/mach-omap2/prm-regbits-34xx.h`
- Purpose: OMAP3430 PRM bit definitions spanning voltage processor/controller, wake group selects, reset causes, IO-chain wakeup, and memory-state tracking.
- Important symbols: `OMAP3430_VP1_TRANXDONE_ST_MASK`, `OMAP3430_EN_IO_CHAIN_MASK`, `OMAP3430_GLOBAL_COLD_RST_MASK`, `OMAP3430_PM_WKEN_DSS_EN_DSS_MASK`, `OMAP3430ES2_SAVEANDRESTORE_SHIFT`.
- Dependencies/integration: central to `prm3xxx.c` for VP IRQ handling, PM setup, reset decoding, wakeup routing, and SAR support.
- Risks/study notes: broad scope and ES-specific bits; comments already note generational variants (`ES2`, `3630`) that matter for correct behavior.

## `sources/bpf-next/arch/arm/mach-omap2/prm-regbits-44xx.h`
- Purpose: OMAP44xx PRM bit definitions for reset sources, voltage management, IO wakeup, powerdomain state fields, and VP transaction status.
- Important symbols: `OMAP4430_GLOBAL_WUEN_MASK`, `OMAP4430_WUCLK_CTRL_MASK`, `OMAP4430_LASTPOWERSTATEENTERED_MASK`, `OMAP4430_LOWPOWERSTATECHANGE_MASK`, `OMAP4430_VP_*_TRANXDONE_ST_MASK`.
- Dependencies/integration: used by `prm44xx.c` and `prminst44xx.c` for reset-source translation, PRCM IO wakeup handling, and powerdomain operations.
- Risks/study notes: several masks are overloaded across reset, VP, and powerdomain code paths, so wrong offset pairing would be subtle and dangerous.

## `sources/bpf-next/arch/arm/mach-omap2/prm.h`
- Purpose: common PRM interface contract. It declares shared feature flags, reset-source normalization, the `prm_ll_data` vtable, and generic wrappers used across SoC families.
- Important symbols: `prm_features`, `prm_reboot_mode`, `struct prm_reset_src_map`, `struct prm_ll_data`, feature flags `PRM_HAS_IO_WAKEUP` / `PRM_HAS_VOLTAGE`, and wrapper APIs like `omap_prm_assert_hardreset()`.
- Dependencies/integration: implemented mostly by `prm_common.c`; consumed by all per-SoC PRM backends and by generic power/reset code.
- Risks/study notes: old/deprecated context-loss hooks remain part of the ABI; the common wrapper layer only works if exactly one backend successfully registers.

## `sources/bpf-next/arch/arm/mach-omap2/prm2xxx.c`
- Purpose: OMAP2-specific PRM backend: reset-source decoding, DPLL-based reboot, module IRQ clearing, OMAP2 clockdomain sleep/wakeup helpers, and OMAP2 powerdomain next/current state translation.
- Important symbols: `omap2xxx_prm_reset_src_map`, `omap2xxx_pwrst_to_common_pwrst()`, `omap2_pwrdm_operations`, and registered backend `omap2xxx_prm_ll_data`.
- Dependencies/integration: builds on generic OMAP2/3 register helpers from `prm2xxx_3xxx.h` and common PRM registration from `prm_common.c`.
- Risks/study notes: OMAP2 power-state encoding differs from later chips (`ON=0`, `RET=1`, `OFF=3` here), so translation helpers are required and easy to overlook.

## `sources/bpf-next/arch/arm/mach-omap2/prm2xxx.h`
- Purpose: OMAP2 PRM register-address and offset definitions for global PRCM registers and module-local PM/RM registers.
- Important symbols: `OMAP2420_PRM_REGADDR`, `OMAP2430_PRM_REGADDR`, `OMAP2_RM_RSTCTRL`, `OMAP2_PM_PWSTCTRL`, wakeup register offsets (`PM_WKEN`, `PM_WKST`, `PM_WKDEP`).
- Dependencies/integration: used by OMAP2 PRM C code and by code needing hard register addresses like `sdrc2xxx.c`.
- Risks/study notes: contains both absolute address macros and relative register offsets; consumers must know which access style they need.

## `sources/bpf-next/arch/arm/mach-omap2/prm2xxx_3xxx.c`
- Purpose: shared OMAP2/3 PRM mechanics: hardreset assert/deassert, powerdomain memory/logic state accessors, transition wait, and clockdomain wake dependency control.
- Important symbols: `omap2_prm_deassert_hardreset()` uses `omap_test_timeout()`; `omap2_pwrdm_wait_transition()` polls `OMAP_INTRANSITION_MASK`; wkdep helpers operate on `PM_WKDEP`.
- Dependencies/integration: reused directly by OMAP2 and OMAP3 backends, and exported through `pwrdm_ops` assembly in those backends.
- Risks/study notes: several helpers assume caller-provided metadata is valid (`pwrdm->prcm_offs`, bank masks, `clkdm->dep_bit`); no structural validation here.

## `sources/bpf-next/arch/arm/mach-omap2/prm2xxx_3xxx.h`
- Purpose: shared OMAP2/3 PRM register offsets plus inline register access helpers.
- Important symbols: inline `omap2_prm_read_mod_reg()`, `omap2_prm_write_mod_reg()`, `omap2_prm_rmw_mod_reg_bits()`, `omap2_prm_read_mod_bits_shift()`.
- Dependencies/integration: foundational include for nearly all OMAP2/3 PRM code; relies on global `prm_base.va`.
- Risks/study notes: these helpers do raw pointer arithmetic on `prm_base.va`; using them before `omap2_prm_base_init()` would be catastrophic.

## `sources/bpf-next/arch/arm/mach-omap2/prm33xx.c`
- Purpose: AM33xx PRM backend: hardreset control, powerdomain state operations, warm/cold reboot selection, and suspend context save/restore for powerdomains.
- Important symbols: `am33xx_prm_{read,write,rmw}_reg()`, `am33xx_pwrdm_operations`, `am33xx_prm_global_sw_reset()`, and `am33xx_prm_ll_data`.
- Dependencies/integration: uses `prm_base`, `prm_reboot_mode`, `powerdomain` metadata, and common PRM registration. Reboot mode handling explicitly preserves historical warm-reset behavior except for `REBOOT_COLD`.
- Risks/study notes: several helpers return `-EINVAL` only when mask metadata is absent; actual register misuse otherwise goes unchecked. Context restore compares requested vs current powerstate before waiting, which is subtle but important.

## `sources/bpf-next/arch/arm/mach-omap2/prm33xx.h`
- Purpose: AM33xx PRM base, module offsets, and named register addresses.
- Important symbols: `AM33XX_PRM_BASE`, module offsets like `AM33XX_PRM_DEVICE_MOD`, and key state registers such as `AM33XX_PM_MPU_PWRSTCTRL`.
- Dependencies/integration: consumed by `prm33xx.c` and AM33xx low-level suspend code.
- Risks/study notes: mixes module-offset macros and fully resolved register-address macros; keep the distinction straight when writing C vs assembly.

## `sources/bpf-next/arch/arm/mach-omap2/prm3xxx.c`
- Purpose: OMAP3 PRM backend with much broader PM integration: PRCM chained IRQ setup, VP IRQ handling, DPLL reset reboot, IO-chain wakeup management, modem/IVA handling, powerdomain ops, and late DT IRQ hookup.
- Important symbols: `omap3_prcm_irq_setup`, `omap3xxx_prm_reset_src_map`, VP helpers (`omap3_prm_vp_check_txdone`), `omap3_prm_init_pm()`, `omap3_prm_reconfigure_io_chain()`, and `omap3_pwrdm_operations`.
- Dependencies/integration: depends on CM helpers, DT IRQ lookup, SoC feature detection (`omap3_has_io_wakeup`, `omap3_has_io_chain_ctrl`), and common PRM IRQ registration from `prm_common.c`.
- Risks/study notes: many branches depend on silicon revision/features; wakeup and IO-chain code is ES-sensitive. `omap3xxx_prm_clear_mod_irqs()` temporarily enables clocks to clear wakeups, so wrong module/reg selection would affect live hardware behavior.

## `sources/bpf-next/arch/arm/mach-omap2/prm3xxx.h`
- Purpose: OMAP3 PRM register map and OMAP3-specific PM/VC/VP offsets.
- Important symbols: global PRM registers (`OMAP3_PRM_IRQSTATUS_MPU_OFFSET`, `OMAP3_PRM_RSTCTRL_OFFSET`), VC/VP offsets, `OMAP3430_PM_PREPWSTST`, and MPU/IVA group-select registers.
- Dependencies/integration: used by OMAP3 PRM C code and sleep assembly for physical/virtual register references.
- Risks/study notes: file exposes both GR/CCR module-relative and absolute-style address macros; some consumers use only offsets, others use full addresses.

## `sources/bpf-next/arch/arm/mach-omap2/prm44xx.c`
- Purpose: OMAP4-style PRM backend reused across OMAP4/5/DRA7/AM43xx. It implements PRM register access, PRCM IRQ setup, IO wakeup sequencing, reset-source translation, context-loss helpers, OMAP4 powerdomain ops, and AM43xx-specific suspend context handling.
- Important symbols: `omap4_prcm_irq_setup`, `omap44xx_prm_reset_src_map`, `omap4_vp[]`, `omap4_pwrdm_operations`, `prm_save_context()` / `prm_restore_context()`, `cpu_notifier()`, and `omap44xx_prm_init()`.
- Dependencies/integration: uses `prminst44xx` partitioned accessors, DT IRQ lookup, `soc_is_am43xx()`, `of_device_is_compatible(...,"ti,am4-prcm")`, and `enable_off_mode`.
- Risks/study notes: this file serves multiple SoC families by patching a mostly OMAP4 setup at init time. The AM43xx path uses AM43xx offsets/instances inside otherwise OMAP4-oriented logic, which is compact but easy to break. `prm_save_context()` notably reads `AM43XX_PRM_OCP_SOCKET_INST`/`AM43XX_PRM_DEVICE_INST`.

## `sources/bpf-next/arch/arm/mach-omap2/prm44xx.h`
- Purpose: OMAP44xx PRM register map, instance offsets, and key register offsets for the OMAP4 PRM block.
- Important symbols: `OMAP4430_PRM_BASE`, instance offsets, `OMAP4_PRM_IRQSTATUS_MPU_OFFSET`, `OMAP4_PRM_IO_PMCTRL_OFFSET`, voltage controller/proc offsets, and `OMAP4_RM_RSTST`.
- Dependencies/integration: used by `prm44xx.c`, `prminst44xx.c`, and low-level PM code.
- Risks/study notes: generated header exposes only OMAP4430 naming even though some consumers treat it as the generic OMAP4 family map.

## `sources/bpf-next/arch/arm/mach-omap2/prm44xx_54xx.h`
- Purpose: shared OMAP4/OMAP5 PRM API declaration header.
- Important symbols: exported VC/VP accessors and `omap44xx_prm_init()`.
- Dependencies/integration: thin abstraction layer for code that only needs PRM service entry points, not raw register maps.
- Risks/study notes: minimal content; the naming suggests OMAP54xx support but the only init entry point is still `omap44xx_prm_init()`.

## `sources/bpf-next/arch/arm/mach-omap2/prm54xx.h`
- Purpose: OMAP54xx PRM layout definitions.
- Important symbols: `OMAP54XX_PRM_BASE`, instance offsets, and a few device PRM offsets like `OMAP54XX_PRM_VOLTSETUP_*`.
- Dependencies/integration: consumed by generic OMAP4-style PRM instance code and init tables in `prm_common.c`.
- Risks/study notes: much sparser than `prm44xx.h`; it is mostly there to supply instance offsets and selected device-PRM offsets.

## `sources/bpf-next/arch/arm/mach-omap2/prm7xx.h`
- Purpose: DRA7xx PRM layout definitions.
- Important symbols: `DRA7XX_PRM_BASE`, many instance offsets (`DSP1`, `IPU`, `EVE*`, `RTC`, `VPE`), and `DRA7XX_CM_CLKSEL_SYS`.
- Dependencies/integration: used by DRA7 init data and generic OMAP4-style PRM access infrastructure.
- Risks/study notes: some instance offsets are non-round values (`COREAON_INST`, `WKUPAON_INST`), so assuming simple 0x100 spacing would be wrong.

## `sources/bpf-next/arch/arm/mach-omap2/prm_common.c`
- Purpose: central PRM/PRCM glue layer. It owns global `prm_base`, PRM feature flags, PRM backend registration, generic PRCM chained interrupt handling, DT-based PRM base mapping, and clock-provider initialization.
- Important symbols: `omap_prcm_irq_handler()`, `omap_prcm_register_chain_handler()`, `prm_register()` / `prm_unregister()`, `omap2_prm_base_init()`, `omap_prcm_init()`, and the per-SoC `omap_prcm_init_data` tables matched by DT compatible strings.
- Dependencies/integration: integrates DT (`of_address_to_resource`, `of_irq_get` indirectly via backends), generic IRQ chip APIs, TI clock provider init, and all SoC-specific PRM backends.
- Risks/study notes: this is the coordination point and single-backend switchboard; double registration is rejected, but multiple DT matches are iterated and each matched node is ioremapped and optionally initialized. IRQ setup allocates descriptors dynamically and creates one generic chip per IRQSTATUS/IRQENABLE pair.

## `sources/bpf-next/arch/arm/mach-omap2/prminst44xx.c`
- Purpose: partition-aware PRM instance accessor layer for OMAP4-style PRM hardware, including PRCM_MPU support and generic hardreset helpers.
- Important symbols: `_prm_bases[]`, `omap_prm_base_init()`, `omap4_prminst_{read,write,rmw}_inst_reg()`, `omap4_prminst_{assert,deassert,is_hardreset_asserted}()`, and `omap4_prminst_global_warm_sw_reset()`.
- Dependencies/integration: depends on both `prm_base` and `prcm_mpu_base` having been installed; `prm44xx.c` and generic wrappers call into this layer.
- Risks/study notes: accessors `BUG_ON()` invalid partitions or missing bases, so initialization order matters. `prm_dev_inst` is a mutable singleton that selects the device PRM instance used for global operations.

## `sources/bpf-next/arch/arm/mach-omap2/prminst44xx.h`
- Purpose: prototypes for the partition-aware PRM instance access layer.
- Important symbols: `PRM_INSTANCE_UNKNOWN`, getter/setter for `prm_dev_inst`, raw instance accessors, reset helpers, and `omap_prm_base_init()`.
- Dependencies/integration: included by OMAP4-style PRM backends and other code that needs direct partitioned PRM access.
- Risks/study notes: header explicitly notes these low-level functions are exported as a compromise, implying layering is not ideal.

## `sources/bpf-next/arch/arm/mach-omap2/scrm44xx.h`
- Purpose: OMAP44xx SCRM base/offset definitions, currently only exposing `CLKSETUPTIME` and its fields.
- Important symbols: `OMAP4_SCRM_BASE`, `OMAP4_SCRM_CLKSETUPTIME`, `OMAP4_DOWNTIME_MASK`, `OMAP4_SETUPTIME_MASK`.
- Dependencies/integration: likely used by clock/power setup code outside this subset; here it is just a generated map.
- Risks/study notes: tiny, but it defines raw timing fields that are hardware-facing and likely sensitive to clocking assumptions.

## `sources/bpf-next/arch/arm/mach-omap2/sdrc.c`
- Purpose: common OMAP2/3 SDRC/SMS initialization and minimal context-save support.
- Important symbols: global bases `omap2_sdrc_base` / `omap2_sms_base`, `omap2_set_globals_sdrc()`, `omap2_sdrc_init()`, and `omap2_sms_restore_context()`.
- Dependencies/integration: uses inline register helpers from `sdrc.h`; stores `sdrc_init_params_cs0/cs1` for later SDRC timing use elsewhere.
- Risks/study notes: init deliberately avoids setting `PWDENA` due to documented OMAP34xx erratum memory corruption. Only SMS context is saved here, not full SDRC state.

## `sources/bpf-next/arch/arm/mach-omap2/sdrc.h`
- Purpose: SDRC/SMS register helpers, timing-data structures, and register/bit definitions for OMAP2/3 memory controller support.
- Important symbols: inline `sdrc_{read,write}_reg()` and `sms_{read,write}_reg()`, `struct omap_sdrc_params`, `struct memory_timings`, `SDRC_*` register offsets, and refresh-control presets like `SDRC_RFR_CTRL_165MHz`.
- Dependencies/integration: shared by SDRC C and assembly paths; depends on globals set by `omap2_set_globals_sdrc()`.
- Risks/study notes: refresh/timing presets are documented as representative rather than universal; callers changing clock rates must understand the DLL/reprogramming path.

## `sources/bpf-next/arch/arm/mach-omap2/sdrc2xxx.c`
- Purpose: OMAP2 SDRC timing/DLL management during CORE clock changes.
- Important symbols: `mem_timings`, `curr_perf_level`, `omap2xxx_sdrc_reprogram()`, `omap2xxx_sdrc_init_params()`, `omap2xxx_sdrc_dll_is_unlocked()`.
- Dependencies/integration: tied to PRCM voltage-setup registers, SDRC state, and SRAM helper routines `omap2_sram_reprogram_sdrc()` / `omap2_sram_ddr_init()`.
- Risks/study notes: this is low-level clock/memory retiming code with IRQs disabled and SRAM trampolines. Behavior depends on DDR vs SDR mode and chip-select selection; comments note it intentionally violates normal C ABI expectations during SRAM calls.

## `sources/bpf-next/arch/arm/mach-omap2/sleep24xx.S`
- Purpose: OMAP24xx suspend/resume assembly trampoline for deep sleep around SDRC self-refresh and DLL reload.
- Important symbols: `omap24xx_cpu_suspend`, `omap24xx_cpu_suspend_sz`, hardcoded SDRC base constant `A_SDRC0_V`.
- Dependencies/integration: uses physical/virtual SDRC addresses and assumes inputs in `r0`/`r1`/`r2` are DLL control, `SDRC_DLLA_CTRL`, and `SDRC_POWER`.
- Risks/study notes: timing is fixed by spin loops, not dynamic polling except for wake wait. The path explicitly relies on post-WFI DPLL/DLL stabilization delays and is sensitive to exact hardware behavior.

## `sources/bpf-next/arch/arm/mach-omap2/sleep33xx.S`
- Purpose: AM33xx SRAM suspend/resume code handling cache maintenance, EMIF self-refresh/context save, optional WKUP_M3 wake registration, and deep-sleep resume.
- Important symbols: `am33xx_do_wfi`, `am33xx_resume_from_deep_sleep`, `am33xx_pm_sram`, `am33xx_pm_ro_sram_data`, and flag-driven branches using `WFI_FLAG_*`.
- Dependencies/integration: consumes SRAM-resident EMIF function table offsets from `<linux/ti-emif-sram.h>`, PM data layout offsets from `pm-asm-offsets.h`, and CM clockctrl constants.
- Risks/study notes: logic depends heavily on `wfi_flags`; wrong flag combinations could skip required cache or EMIF steps. Resume address is computed as `cpu_resume - PAGE_OFFSET + 0x80000000`, so physical/virtual mapping assumptions are baked in.

## `sources/bpf-next/arch/arm/mach-omap2/sleep34xx.S`
- Purpose: OMAP3 suspend/resume assembly, covering non-OFF and OFF flows, SDRC self-refresh handling, L1/L2/cache coherency transitions, secure monitor calls, and silicon-specific restore fixes.
- Important symbols: `omap34xx_cpu_suspend`, `omap3_do_wfi`, `omap3_restore_es3`, `omap3_restore_3630`, `omap3_restore`, `es3_sdrc_fix`, and `enable_omap3630_toggle_l2_on_restore`.
- Dependencies/integration: depends on PRM/CM/SDRC/control register maps, SRAM entrypoints, secure monitor services, and scratchpad/SAR conventions.
- Risks/study notes: this is highly silicon- and security-state-dependent. Paths branch on previous powerstate, HS/GP behavior, and 3630-specific L2 handling. The file is explicitly forced to ARM mode for firmware interop.

## `sources/bpf-next/arch/arm/mach-omap2/sleep43xx.S`
- Purpose: AM43xx SRAM suspend/resume assembly for MPU/EMIF/RTC-only modes, including L2 handling, EMIF poweroff control, RTC PMIC-assisted power loss, and resume restoration.
- Important symbols: `am43xx_do_wfi`, `am43xx_resume_from_deep_sleep`, `am43xx_pm_sram`, `AM43XX_PRM_EMIF_CTRL_OFFSET`, RTC PMIC bits, and optional L2 secure monitor operations.
- Dependencies/integration: consumes AM43xx CM/PRM constants, EMIF SRAM callbacks, PM layout offsets, secure monitor constants, and `WFI_FLAG_*`.
- Risks/study notes: combines AM33xx-style suspend flow with AM43xx-specific RTC-only and EMIF poweroff behavior. It preloads RTC virtual mappings to avoid page walks after DDR disappears, which is a subtle but critical detail.

## `sources/bpf-next/arch/arm/mach-omap2/sleep44xx.S`
- Purpose: OMAP4 SMP suspend/resume assembly for CPU dormant/OFF states, including L1/L2 cache maintenance, SCU coherency transitions, secure monitor calls, and CPU wake restore entry.
- Important symbols: `omap4_finish_suspend`, `omap4_cpu_resume`, `omap_do_wfi`, SMC macros and monitor indices (`OMAP4_MON_*`), SAR RAM offsets (`OMAP44XX_SAR_RAM_BASE`).
- Dependencies/integration: depends on secure monitor services, SCU/L2 helpers, SAR RAM layout, and generic `cpu_resume`.
- Risks/study notes: only built for `CONFIG_SMP && CONFIG_PM`; logic diverges for HS vs GP devices. It carefully handles coherent-to-noncoherent transitions, which are notoriously failure-prone if ordering or monitor calls are wrong.

## `sources/bpf-next/arch/arm/mach-omap2/smartreflex-class3.c`
- Purpose: SmartReflex class 3 policy glue that wires SmartReflex enable/disable/configure callbacks to VP and voltage-domain services.
- Important symbols: `sr_class3_enable()`, `sr_class3_disable()`, `sr_class3_configure()`, and registered `class3_data`.
- Dependencies/integration: depends on SmartReflex core APIs (`sr_enable`, `sr_disable_errgen`, `sr_register_class`) and voltage-domain/VP helpers (`voltdm_get_voltage`, `omap_vp_enable`, `voltdm_reset`).
- Risks/study notes: enable path refuses to proceed when current voltage is unknown, which prevents blind hardware programming. The class is registered via `omap_late_initcall`, so it is OMAP-gated by the helper macro in `soc.h`.

## `sources/bpf-next/arch/arm/mach-omap2/soc.h`
- Purpose: central OMAP/TI/AM/DRA runtime SoC identification header. It defines revision encoding helpers, `soc_is_*`/`cpu_is_*` predicates, feature-bit helpers, and OMAP-scoped initcall wrappers.
- Important symbols: `omap_rev()`, `omap_type()`, macro generators (`IS_OMAP_CLASS`, `IS_AM_SUBCLASS`, etc.), `omap_features`, `OMAP3_HAS_*`, `OMAP4_HAS_PERF_SILICON`, and `omap_*_initcall()` wrappers.
- Dependencies/integration: included across the mach-omap2 tree; predicates are compile-time gated by Kconfig and runtime gated by encoded revision values.
- Risks/study notes: many `soc_is_*` macros default to `0` and are later redefined under config guards, so behavior depends on both build config and runtime revision state. The revision encoding constants at the bottom are effectively part of the platform ABI for feature detection.
