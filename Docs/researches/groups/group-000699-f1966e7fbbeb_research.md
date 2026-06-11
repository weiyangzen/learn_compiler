## `sources/bpf-next/arch/arm/mach-imx/mmdc.c`
- DDR-controller support plus optional `perf` PMU for i.MX6 MMDC. `imx_mmdc_probe()` enables the IPG clock, maps MMDC registers, captures global `ddr_type` from `MMDC_MDMISC`, enables automatic power saving via `MMDC_MAPSR`, and conditionally registers a PMU.
- Important symbols: `struct mmdc_pmu`, fixed counter IDs `TOTAL_CYCLES`..`WRITE_BYTES`, sysfs event/format attrs, `imx_mmdc_get_ddr_type()`. Dependencies are DT compatibles `fsl,imx6q-mmdc` / `fsl,imx6qp-mmdc`, perf core, hrtimer polling, CPU hotplug, and clocks. Risks/study notes: PMU is polling-only because hardware exposes no IRQ; `ddr_type` is a file-global singleton; PMU behavior differs by `MMDC_FLAG_PROFILE_SEL`; PM code in `pm-imx6.c` consumes `imx_mmdc_get_ddr_type()`.

## `sources/bpf-next/arch/arm/mach-imx/mx27.h`
- Tiny SoC header defining i.MX27 physical windows for AIPI, SAHB1, and X_MEMC plus `MX27_IO_P2V(x)`.
- Dependency is the generic `IMX_IO_P2V` mapping macro and `SZ_*` constants from surrounding ARM headers. Study note: this file is pure address metadata, no behavior.

## `sources/bpf-next/arch/arm/mach-imx/mx2x.h`
- Shared i.MX21/i.MX27 hardware map header. It enumerates AIPI and SAHB1 peripheral base addresses, fixed legacy IRQ numbers, and DMA request IDs.
- Integration role is compile-time wiring for legacy mach code and drivers that still use hard-coded SoC constants instead of DT discovery. Risk: all IRQ and DMA mappings are fixed numeric ABI, so any mismatch against actual silicon/manuals propagates widely.

## `sources/bpf-next/arch/arm/mach-imx/mx31.h`
- Minimal i.MX31-specific base-address header for AIPS1/2, SPBA0, AVIC, and X_MEMC, plus `MX31_IO_P2V`.
- Study note: it complements the fuller family-level `mx3x.h`; this file is mostly a compact per-SoC alias layer.

## `sources/bpf-next/arch/arm/mach-imx/mx35.h`
- Minimal i.MX35-specific base-address header mirroring `mx31.h` structure with MX35 constants.
- Integration role is the same as `mx31.h`: supply SoC-local physical windows and virtual mapping macro aliases to other mach-imx code.

## `sources/bpf-next/arch/arm/mach-imx/mx3x.h`
- Full i.MX3x family map header. It documents virtual/physical memory layout and defines register windows for AIPS, SPBA, AVIC, memory controller blocks, chip-select regions, and a large set of fixed IRQ IDs.
- Dependencies are legacy ARM IRQ numbering (`NR_IRQS_LEGACY`) and shared mapping macros. Study note: this is the central constant catalog for MX31/MX35-era code; risks are the same as other legacy map headers, namely hard-coded addresses and interrupts with no runtime validation.

## `sources/bpf-next/arch/arm/mach-imx/mxc.h`
- Common i.MX helper header. It exposes CPU-type predicates like `cpu_is_imx6sl()` / `cpu_is_imx6q()`, declares `tzic_enable_wake()` and `get_cpu_op`, defines `IMX_DDR_TYPE_LPDDR2`, and aliases relaxed MMIO helpers as `imx_readl/writel`.
- Dependencies are `soc/imx/cpu.h`, the global `__mxc_cpu_type`, and config gating such as `CONFIG_SOC_IMX6SL`. Study note: many PM paths depend on these helpers for SoC-specific register programming.

## `sources/bpf-next/arch/arm/mach-imx/platsmp.c`
- SMP bring-up code for i.MX and LS1021A families. It maps the SCU (`imx_scu_map_io()`), enables it, computes CPU count, programs jump vectors through `imx_set_cpu_jump()`, and provides `smp_operations` for i.MX, i.MX7, and LS1021A.
- Dependencies: SCU helpers, CP15 access, device tree CPU enumeration, and `common.h`/`hardware.h` routines such as `imx_enable_cpu()`. Risks/study notes: i.MX7 cannot query SCU core count so it trusts DT; LS1021A uses a scratch register boot protocol; `BUG_ON(!dcfg_base)` makes early boot brittle if DT mapping fails.

## `sources/bpf-next/arch/arm/mach-imx/pm-imx25.c`
- Very small suspend backend for i.MX25. It only supports `PM_SUSPEND_MEM` and enters WFI via `cpu_do_idle()`, then registers `platform_suspend_ops`.
- Study note: behavior is intentionally shallow; there is no extra clock or DDR preparation in visible code.

## `sources/bpf-next/arch/arm/mach-imx/pm-imx27.c`
- i.MX27 suspend path. On `PM_SUSPEND_MEM` it maps the CCM node, clears `MPEN`/`SPEN` in `CSCR` to disable MPLL/SPLL, and executes WFI.
- Dependencies are DT lookup of `"fsl,imx27-ccm"` and `imx_readl/imx_writel`. Risks/study notes: the visible code remaps CCM during suspend entry and does not show a matching `iounmap()`/`of_node_put()`, so lifetime cleanup is not obvious here.

## `sources/bpf-next/arch/arm/mach-imx/pm-imx5.c`
- Main PM implementation for i.MX51/i.MX53. It configures low-power modes (`mx5_cpu_lp_set()`), provides suspend and idle hooks, allocates OCRAM for suspend code, builds `struct imx5_cpu_suspend_info`, copies `imx53_suspend` there with `fncpy()`, and registers suspend ops.
- Dependencies: clocks, `gen_pool` OCRAM allocation, cpuidle, low-level assembly in `suspend-imx53.S`, and PM-related registers in CCM/Cortex/GPC/M4IF/IOMUXC. Risks/study notes: `struct imx5_cpu_suspend_info` layout is an ABI with assembly and must stay synchronized; failure paths only partially unwind mapped state; i.MX53 gets special DDR IO handling through `imx53_suspend_io_config`.

## `sources/bpf-next/arch/arm/mach-imx/pm-imx6.c`
- Full i.MX6 PM stack for standby and suspend-to-RAM across multiple SoC variants. It defines per-SoC `imx6_pm_socdata`, prepares OCRAM-resident suspend code and `struct imx6_cpu_pm_info`, programs CCM low-power mode in `imx6_set_lpm()`, manages RBC and well-bias settings, and installs suspend ops.
- Dependencies: DT compatibles for MMDC/SRC/IOMUXC/GPC/PL310, `imx_mmdc_get_ddr_type()`, GPC/anatop helpers, syscon/regmap, and low-level `imx6_suspend` assembly. Risks/study notes: the `imx6_cpu_pm_info` layout is tightly coupled to `suspend-imx6.S`; the visible code embeds erratum workaround `ERR007265`; SoC selection depends on CPU-type helpers and exact DT compatible strings.

## `sources/bpf-next/arch/arm/mach-imx/pm-imx7ulp.c`
- Simple i.MX7ULP low-power-mode programming around `SMC_PMCTRL`. `imx7ulp_set_lpm()` selects run/wait/stop encodings and `imx7ulp_pm_init()` maps the SMC1 block and forces run mode initially.
- Dependencies are DT compatible `"fsl,imx7ulp-smc1"` and `enum ulp_cpu_pwr_mode` from shared headers. Study note: there is no suspend framework registration here, only low-level mode selection.

## `sources/bpf-next/arch/arm/mach-imx/resume-imx6.S`
- Physical resume trampoline for i.MX6. It invalidates L1, optionally resumes L2C310, then branches into generic `cpu_resume`.
- Integration role: `pm-imx6.c` stores `__pa_symbol(v7_cpu_resume)` in OCRAM metadata so low-level suspend code can resume into this entry point.

## `sources/bpf-next/arch/arm/mach-imx/src.c`
- SRC driver plus SMP helper backend. It exposes reset-controller operations via `imx_src_reset_module()`, CPU bring-up helpers `imx_enable_cpu()`, `imx_set_cpu_jump()`, and per-CPU argument registers, plus separate init paths for classic SRC and i.MX7 SRC/GPCv2.
- Dependencies: DT mapping, reset-controller core, SMP logical-to-hardware CPU mapping, and GPC power sequencing for i.MX7. Risks/study notes: reset support is only registered for `fsl,imx51-src` in the visible match table; i.MX7 init is separate and stateful through global `gpr_v2`/`gpc_base`; some early-return paths do not show full node cleanup.

## `sources/bpf-next/arch/arm/mach-imx/ssi-fiq-ksym.c`
- Pure export file for SSI FIQ support symbols from platform data: buffers, handler bounds, and base pointer.
- Integration role: lets loadable code reference the FIQ handler data defined in `ssi-fiq.S`.

## `sources/bpf-next/arch/arm/mach-imx/ssi-fiq.S`
- Hand-written FIQ handler that services SSI TX/RX FIFO activity from fixed buffers. It uses `r8`/`r9` packed offset+size state, conditionally pumps four 16-bit words per invocation, and handles AC97 slot-skipping on RX.
- Important symbols are the raw label range `imx_ssi_fiq_start`..`imx_ssi_fiq_end` and mutable words `imx_ssi_fiq_base`, `imx_ssi_fiq_rx_buffer`, `imx_ssi_fiq_tx_buffer`. Risks/study notes: it is intentionally not marked with `ENDPROC()` because the code body is copied elsewhere; callers must honor the register contract.

## `sources/bpf-next/arch/arm/mach-imx/suspend-imx53.S`
- OCRAM-resident i.MX53 suspend routine. It saves selected IOMUXC pad values, sets M4IF `FDVFS` to force DDR self-refresh, rewrites pads into low-power state, executes WFI, then restores pads and clears `FDVFS`.
- Dependencies are exact field offsets of `struct imx5_cpu_suspend_info` from `pm-imx5.c`. Risk: any struct layout drift breaks assembly silently.

## `sources/bpf-next/arch/arm/mach-imx/suspend-imx6.S`
- OCRAM-resident i.MX6 suspend path. It stores physical resume information into SRC GPRs, synchronizes L2, forces MMDC self-refresh, floats DDR IOs, stages RBC timing, enters WFI, then restores IOs and resumes either directly or via the `resume:` path.
- Dependencies: exact offsets of `struct imx6_cpu_pm_info`, MMDC/SRC/GPC/CCM register semantics, and `IMX_DDR_TYPE_LPDDR2` handling. Risks/study notes: this file is ABI-coupled to C metadata and has many timing-sensitive busy loops.

## `sources/bpf-next/arch/arm/mach-imx/system.c`
- Reset and L2 setup for i.MX. `mxc_restart()` asserts watchdog reset, with extra writes for i.MX6 erratum `ERR004346`, and falls back to `soft_restart(0)`; `mxc_arch_reset_init()` wires the watchdog base/clock; `imx_init_l2cache()` tunes PL310 prefetch state if the cache is still disabled.
- Dependencies: watchdog clock lookup `imx2-wdt.0`, relaxed MMIO aliases, PL310 register definitions. Study note: restart reliability depends on platform watchdog behavior; cache init only tweaks prefetch, not full controller enable.

## `sources/bpf-next/arch/arm/mach-imx/tzic.c`
- TrustZone Interrupt Controller irqchip implementation. It initializes the controller from DT, creates a legacy IRQ domain for 128 interrupts, installs generic irq chips for 32-IRQ banks, provides IRQ/FIQ split support when enabled, and exposes `tzic_enable_wake()` for low-power entry synchronization.
- Dependencies: irqdomain/generic-chip core, `common.h` MMIO wrappers, optional `CONFIG_FIQ` and `CONFIG_PM`. Risks/study notes: it uses fixed bank count and legacy IRQ allocation; `tzic_enable_wake()` is a functional dependency for deeper i.MX5 low-power states.

## `sources/bpf-next/arch/arm/mach-ixp4xx/Kconfig`
- Declares `ARCH_IXP4XX` for XScale IXP4xx platforms. It requires `ARCH_MULTI_V5`, big-endian CPU mode, and selects the expected timer/IRQ/I2C/GPIO/DT support blocks.
- Study note: the selected symbols encode platform assumptions, especially appended DTB support for old RedBoot bootloaders.

## `sources/bpf-next/arch/arm/mach-ixp4xx/Makefile`
- Builds only `ixp4xx-of.o` in this directory.
- Integration role: this mach variant is DT-only in the visible subset.

## `sources/bpf-next/arch/arm/mach-ixp4xx/ixp4xx-of.c`
- Minimal DT machine descriptor for four IXP4xx SoC families via compatible strings `intel,ixp42x`..`intel,ixp46x`.
- Study note: there is no extra init hook here; board differentiation is expected to happen in DT and shared subsystems.

## `sources/bpf-next/arch/arm/mach-keystone/Kconfig`
- Declares `ARCH_KEYSTONE` for TI Keystone. It selects GIC, arch timer, Keystone timer, reset-controller support, Keystone clocks, and PM domains.
- Study note: `ZONE_DMA if ARM_LPAE` hints that DMA aperture handling matters on LPAE Keystone systems.

## `sources/bpf-next/arch/arm/mach-keystone/Makefile`
- Builds `keystone.o` only.
- Integration role: all visible mach-keystone logic is concentrated in one source file.

## `sources/bpf-next/arch/arm/mach-keystone/keystone.c`
- Device-tree machine support for Keystone2. It installs a platform PM domain with PM clock notifiers, applies DMA offseting for non-DT-created devices on LPAE/high-memory systems, and implements `pv_fixup` so kernels can run when DRAM sits in the high physical window.
- Important symbols: `keystone_pm_runtime_init()`, `keystone_platform_notifier`, `keystone_pv_fixup()`, and the `DT_MACHINE_START`. Risks/study notes: `pv_fixup` only accepts two physical windows and prints a critical error otherwise; DMA-offset hack only applies to devices lacking `of_node`.

## `sources/bpf-next/arch/arm/mach-lpc18xx/Makefile`
- Builds `board-dt.o` only.
- Study note: visible support is minimal DT machine registration.

## `sources/bpf-next/arch/arm/mach-lpc18xx/board-dt.c`
- DT machine descriptor for LPC18xx/43xx using compatibles `nxp,lpc1850`, `nxp,lpc4350`, and `nxp,lpc4370`.
- Integration role: no local init hooks are visible, so platform setup is delegated to generic DT-populated drivers.

## `sources/bpf-next/arch/arm/mach-lpc32xx/Kconfig`
- Declares `ARCH_LPC32XX` for ARM926-based LPC32xx. It selects AMBA, its timer clocksource, GPIO, and optional DMAMUX support for PL08X.
- Study note: this is a little-endian, `ARCH_MULTI_V5` platform with non-DT legacy pieces still visible below.

## `sources/bpf-next/arch/arm/mach-lpc32xx/Makefile`
- Builds shared setup (`common.o`, `serial.o`), PM (`pm.o`, `suspend.o`), and board support (`phy3250.o`).
- Integration role: unlike some other mach dirs, LPC32xx still carries board-specific init code.

## `sources/bpf-next/arch/arm/mach-lpc32xx/common.c`
- Shared LPC32xx helpers. It exposes the 128-bit chip UID, detects IRAM size by probing aliasing behavior, configures MAC PHY pin mode, installs static I/O mappings, and publishes the UID into `system_serial_*` during `arch_initcall`.
- Dependencies: `lpc32xx.h` register macros, raw MMIO access, and ARM map APIs. Risks/study notes: IRAM sizing temporarily writes to memory to detect bank count; `lpc32xx_return_iram()` is exported and also returns DMA and virtual bases for low-level users.

## `sources/bpf-next/arch/arm/mach-lpc32xx/common.h`
- Header declaring shared LPC32xx init hooks, UID accessor, and suspend-code size symbols.
- Study note: `lpc32xx_sys_suspend` / `_sz` are the C-to-assembly linkage between PM C code and `suspend.S`.

## `sources/bpf-next/arch/arm/mach-lpc32xx/lpc32xx.h`
- Large platform header with physical base addresses, MMIO translation macros, and a wide register/bitfield catalog for clock/power, interrupt, timer, UART, GPIO, and USB blocks.
- Integration role: this is the central hardware ABI layer for all visible LPC32xx C and assembly files. Risk: many macros embed `io_p2v()` directly, so they assume the fixed early mapping layout.

## `sources/bpf-next/arch/arm/mach-lpc32xx/phy3250.c`
- Board/SoC init for LPC32xx DT machines. It provides PL08X DMA channel descriptions for SLC/MLC NAND, supplies auxiliary platform data via `of_dev_auxdata`, initializes serial, and populates DT devices.
- Dependencies: PL08X DMA API, LPC32xx NAND platform-data structs, and `lpc32xx_serial_init()`. Study note: despite the filename, the DT machine compatible list covers multiple LPC32xx variants.

## `sources/bpf-next/arch/arm/mach-lpc32xx/pm.c`
- High-level suspend implementation. It copies `lpc32xx_sys_suspend` into IRAM, calls it there after cache flush, then restores original IRAM contents; `lpc32xx_pm_init()` also enables automatic SDRAM clock disable on self-refresh and registers suspend ops.
- Dependencies: IRAM base macros, `lpc32xx_sys_suspend_sz`, and the assembly routine in `suspend.S`. Risks/study notes: suspend is IRAM-copy based because DRAM may disappear; temporary IRAM backup uses `kmemdup()` of live executable memory.

## `sources/bpf-next/arch/arm/mach-lpc32xx/serial.c`
- Early UART bring-up and workaround code. `lpc32xx_serial_init()` enables UART clocks, programs divider registers, flushes RX FIFOs twice to dodge a hardware bug, and disables problematic modes on UART6 and UART5; `lpc32xx_loopback_set()` toggles HSUART loopback as an erratum workaround.
- Dependencies: clock framework, raw register access via `lpc32xx.h`, and UART control registers. Risks/study notes: hardware bug workarounds are embedded directly in init order; the code enables clocks but does not show matching disable paths.

## `sources/bpf-next/arch/arm/mach-lpc32xx/suspend.S`
- Low-level IRAM suspend code. It puts SDRAM into self-refresh, switches from run to direct-run, disables the HCLK PLL, enters halt mode, restores the PLL and DRAM clocks after wake, and exits self-refresh before returning.
- Dependencies are the MMIO constants in `lpc32xx.h` and the copy/size linkage expected by `pm.c`. Study note: the routine stores caller registers in a scratch area within the copied IRAM image itself.

## `sources/bpf-next/arch/arm/mach-mediatek/Kconfig`
- Declares `ARCH_MEDIATEK` and individual ARMv7 SoC switches for MT27xx/65xx/76xx/81xx families, selecting GIC, timer, pinctrl, and in some cases arch timer support.
- Study note: suboptions default to `ARCH_MEDIATEK`, so enabling the family exposes multiple SoC compatibles unless trimmed manually.

## `sources/bpf-next/arch/arm/mach-mediatek/Makefile`
- Builds `mediatek.o` always and `platsmp.o` when `CONFIG_SMP` is enabled.
- Integration role: single-core boot and timer init live separately from SMP boot code.

## `sources/bpf-next/arch/arm/mach-mediatek/mediatek.c`
- DT machine descriptor plus timer bring-up. `mediatek_timer_init()` conditionally pokes a hard-coded GPT6 register on older SoCs to ungate arch timer clocks, then runs `of_clk_init()` and `timer_probe()`.
- Risks/study notes: the GPT6 MMIO address is literal and only guarded by machine compatibles; if the assumption changes, timer init can fail early.

## `sources/bpf-next/arch/arm/mach-mediatek/platsmp.c`
- MediaTek SMP secondary boot support. It stores per-SoC boot metadata in `struct mtk_smp_boot_info`, selects the matching table by compatible, maps either reserved TrustZone memory or an MMIO block, writes `secondary_startup_arm` to the jump register, and wakes CPUs by writing per-core keys then sending an IPI.
- Dependencies: DT compatibles, `secondary_startup_arm`, and either `phys_to_virt()` or `ioremap()` depending on boot method. Risks/study notes: supported SoCs are table-driven and strict; boot fails if no matching entry or missing key/register mapping for a CPU.

## `sources/bpf-next/arch/arm/mach-meson/Kconfig`
- Declares `ARCH_MESON` with Meson6 and Meson8 family options, selecting GPIO, generic irq chip, GIC, timer, L2X0, pinctrl, and SMP support blocks.
- Study note: Meson8 also selects common clock and GPIO IRQ support, so feature split is partly SoC-generation specific.

## `sources/bpf-next/arch/arm/mach-meson/Makefile`
- Builds `meson.o` for the family and `platsmp.o` when SMP is enabled.
- Integration role: common DT registration is separate from CPU power/reset sequencing.

## `sources/bpf-next/arch/arm/mach-meson/meson.c`
- Minimal DT machine descriptor for Meson6/Meson8/Meson8b/Meson8m2, with neutral PL310 aux settings.
- Study note: no init hooks are visible here; runtime setup is expected from subsystem drivers and optional SMP code.

## `sources/bpf-next/arch/arm/mach-meson/platsmp.c`
- SMP and CPU hotplug implementation for Meson8/Meson8b. It maps SRAM/SCU/PMU blocks, writes secondary boot addresses into SRAM, manages reset controls and PMU bits to power up/down CPUs, and optionally powers off hotplugged cores.
- Dependencies: DT mappings, syscon regmap PMU access, reset-controller API, SCU helpers, and hotplug hooks. Risks/study notes: the boot sequence is generation-specific (`meson8` vs `meson8b`); hotplug kill paths poll PMU/SCU state with timeouts and rely on correct reset isolation ordering.

## `sources/bpf-next/arch/arm/mach-milbeaut/Kconfig`
- Declares `ARCH_MILBEAUT` and the `ARCH_MILBEAUT_M10V` suboption, selecting GIC, arch timer, Milbeaut timer, and pinctrl support.
- Study note: only the M10V/SC2000 branch is visible in this subset.

## `sources/bpf-next/arch/arm/mach-milbeaut/Makefile`
- Builds `platsmp.o` only when SMP is enabled.
- Integration role: PM and SMP live together in the same source file.

## `sources/bpf-next/arch/arm/mach-milbeaut/platsmp.c`
- Milbeaut M10V SMP plus suspend implementation. It maps an SMP SRAM region, writes `secondary_startup` addresses per CPU, supports hotplug with `gic_cpu_if_down()` and WFI, and registers standby/mem suspend ops where suspend-to-RAM uses `cpu_suspend()` and a custom `m10v_die()` reset path.
- Dependencies: GIC, MPIDR decoding, `cpu_pm`, `cpu_reset`, and DT compatible `"socionext,milbeaut-smp-sram"`. Risks/study notes: `KERNEL_UNBOOT_FLAG` is the SRAM-side boot protocol marker; PM registration is restricted to machine compatible `"socionext,milbeaut-evb"`.

## `sources/bpf-next/arch/arm/mach-mmp/Kconfig`
- Declares the Marvell MMP family and DT-capable subtargets for ARMv5 MMP, ARMv7 MMP2, and ARMv7 MMP3, along with CPU-specific selectors.
- Study note: timer, pinctrl, reset-controller, cache, and PM-domain selections differ by generation, so Kconfig carries a large part of the architecture split.

## `sources/bpf-next/arch/arm/mach-mmp/Makefile`
- Builds shared `common.o` and `time.o`, optional `platsmp.o` for `MACH_MMP3_DT`, and DT machine files for MMP/MMP2/MMP3 depending on config.
- Integration role: timekeeping is shared across the family.

## `sources/bpf-next/arch/arm/mach-mmp/addr-map.h`
- Shared physical/virtual mapping constants for APB, AXI, PGU, and on-chip blocks like APMU/APBC/MPMU/CIU/SCU.
- Study note: these macros are heavily used by `common.c`, timer code, and MMP3 SMP bring-up to access MMIO without runtime discovery.

## `sources/bpf-next/arch/arm/mach-mmp/common.c`
- Shared MMP mapping code. It installs fixed I/O windows, reads `MMP_CHIPID` early into exported `mmp_chip_id`, and adds the PGU mapping for MMP2/MMP3 in `mmp2_map_io()`.
- Dependencies: address-map macros and `linux/soc/mmp/cputype.h`. Study note: early chip-id capture is one reason this platform still uses classic mach map hooks.

## `sources/bpf-next/arch/arm/mach-mmp/common.h`
- Small header declaring timer and I/O map init entry points.
- Integration role: included by DT machine descriptors.

## `sources/bpf-next/arch/arm/mach-mmp/mmp-dt.c`
- DT machine descriptors for PXA168 and PXA910. Shared `mmp_init_time()` optionally initializes Tauros2 cache, then initializes clocks and probes timers.
- Study note: visible board matching is board-level (`mrvl,pxa168-aspenite`, `mrvl,pxa910-dkb`), not just SoC-level.

## `sources/bpf-next/arch/arm/mach-mmp/mmp2-dt.c`
- DT machine descriptor for MMP2 with the same time-init flow as `mmp-dt.c` but using `mmp2_map_io()`.
- Study note: the compatible match is generic `"mrvl,mmp2"`.

## `sources/bpf-next/arch/arm/mach-mmp/mmp3.c`
- DT machine descriptor for MMP3. It reuses `mmp2_map_io()` and sets explicit PL310 aux control values for write-allocate/data/instruction prefetch.
- Risks/study notes: the machine ID token is `MMP2_DT` even though the display name is “Marvell MMP3”, so readers should treat the macro name as historical, not semantic.

## `sources/bpf-next/arch/arm/mach-mmp/platsmp.c`
- MMP3 SMP boot backend. It enables the SCU and boots secondaries by writing `secondary_startup` to `SW_BRANCH_VIRT_ADDR`, which the ROM on the second core apparently polls.
- Study note: no IPI is used here; boot protocol is just a non-zero branch address register.

## `sources/bpf-next/arch/arm/mach-mmp/regs-timers.h`
- Register and bitfield definitions for the MMP timer block, including comparator, interrupt, periodic-load, and watchdog offsets.
- Integration role: used directly by `time.c` for clocksource/clockevent programming.

## `sources/bpf-next/arch/arm/mach-mmp/time.c`
- Clocksource and clockevent driver for the MMP timer block. Timer 1 is used as a free-running clocksource/sched_clock, timer 0 comparator as oneshot clockevent; `mmp_dt_init_timer()` obtains clock rate and IRQ from DT and maps the MMIO block.
- Dependencies: `regs-timers.h`, DT clocks/IRQs, and CPU-type helpers for timer source selection. Risks/study notes: timer reads must go through `CVWR` with delay because direct `CR` reads are metastable per the comment.

## `sources/bpf-next/arch/arm/mach-mstar/Kconfig`
- Declares `ARCH_MSTARV7` and the `MACH_INFINITY` SoC line, selecting GIC, heavy memory barriers, arch timer, IRQ, and MPLL support.
- Study note: help text frames this as shared support for multiple MStar/Sigmastar Armv7 families with similar hardware blocks.

## `sources/bpf-next/arch/arm/mach-mstar/Makefile`
- Builds `mstarv7.o` for the architecture.
- Integration role: all visible support is collapsed into a single source file.

## `sources/bpf-next/arch/arm/mach-mstar/mstarv7.c`
- DT machine support plus custom memory barrier and SMP boot. It maps an “L3 bridge” block and installs `soc_mb = mstarv7_mb` to flush pending writes for DMA correctness; with SMP it can boot only CPU1 by programming a boot address and unlock register in `mstar,smpctrl`.
- Dependencies: DT MMIO lookup, `soc_mb`, and `secondary_startup_arm`. Risks/study notes: DMA correctness depends on successfully installing `soc_mb`; the SMP path explicitly rejects CPUs other than 1.

## `sources/bpf-next/arch/arm/mach-mv78xx0/Kconfig`
- Declares legacy Marvell MV78xx0 support for little-endian ARMv5 with ATAGS, GPIO, MBUS, legacy Orion platform code, and optional Buffalo WXL board support.
- Study note: this is not DT-first; board enablement is still Kconfig-driven.

## `sources/bpf-next/arch/arm/mach-mv78xx0/Makefile`
- Builds core SoC support (`common.o`, `mpp.o`, `irq.o`, `pcie.o`) and conditionally the Buffalo board file.
- Integration role: this mach directory relies heavily on shared `plat-orion` code, reflected by the include path override.

## `sources/bpf-next/arch/arm/mach-mv78xx0/bridge-regs.h`
- Small header for bridge-controller register addresses, reset bits, IRQ-controller offsets, and timer base constants derived from `mv78xx0.h`.
- Study note: consumed by reset, timer, and IRQ code; no behavior here.

## `sources/bpf-next/arch/arm/mach-mv78xx0/buffalo-wxl-setup.c`
- Board file for Buffalo Terastation WXL. It configures MPP pins, initializes Ethernet/SATA/UART/EHCI/XOR/crypto/I2C blocks through `mv78xx0_*` helpers, registers an RTC and GPIO-key platform device, powers USB ports, and conditionally initializes PCIe on core 0.
- Dependencies: legacy machine ID `machine_is_terastation_wxl()`, many shared MV78xx0 init helpers, gpio-keys, I2C board info. Risks/study notes: this is classic board-file style with hard-coded GPIO numbers and peripheral topology.

## `sources/bpf-next/arch/arm/mach-mv78xx0/common.c`
- Core MV78xx0 SoC support. It derives core index and clocks from strap registers, installs per-core MMIO mappings, registers the fixed `tclk`, initializes EHCI/GE/I2C/SATA/UART/XOR/CESA helpers, initializes MBUS/timer base, prints SoC identity, and implements software reset.
- Dependencies: Orion platform helpers, MBUS, Feroceon L2, strap register definitions from `mv78xx0.h`. Risks/study notes: clock calculation is strap-decoded and panics on unknown values; `mv78xx0_map_io()` chooses different physical core-register windows depending on the running core.

## `sources/bpf-next/arch/arm/mach-mv78xx0/common.h`
- Header declaring MV78xx0 SoC init functions and subsystem bring-up helpers.
- Integration role: board files and peer sources depend on it as the public SoC API.

## `sources/bpf-next/arch/arm/mach-mv78xx0/irq.c`
- Legacy IRQ setup for MV78xx0. It initializes Orion generic IRQ handling for low/high/error banks, installs a custom `handle_irq` routine that reads cause/mask registers and dispatches the highest pending IRQ, and sets up GPIO IRQs.
- Dependencies: Orion GPIO/IRQ helpers and bridge register offsets. Risks/study notes: the handler short-circuits after the first hit in each bank read, so interrupt latency/order is strictly register-bit driven.

## `sources/bpf-next/arch/arm/mach-mv78xx0/irqs.h`
- Numeric IRQ definitions for low/high/error controllers and GPIO IRQ expansion, ending in `MV78XX0_NR_IRQS`.
- Study note: this header is part of the external ABI for board code and shared Orion helpers.

## `sources/bpf-next/arch/arm/mach-mv78xx0/mpp.c`
- Thin wrapper around Orion MPP configuration. It detects the silicon variant from PCIe device/revision IDs and passes the variant mask plus pin list to `orion_mpp_conf()`.
- Risks/study notes: unsupported variants log an error and return a zero mask, so MPP setup becomes effectively best-effort.

## `sources/bpf-next/arch/arm/mach-mv78xx0/mpp.h`
- Very large pinmux macro catalog for MV78xx0 MPP pins. It encodes selection value, direction capability, and availability on MV78100 A0 for each pin alternative.
- Integration role: board files like Buffalo WXL compose `wxl_mpp_config[]` from these constants. Risk: all configuration is compile-time, with no runtime validation beyond the lower-level Orion helper.

## `sources/bpf-next/arch/arm/mach-mv78xx0/mv78xx0.h`
- Central MV78xx0 hardware map header. It defines register windows, per-core and shared MMIO bases, PCIe apertures, SRAM/MBUS constants, device IDs, revision IDs, and many subsystem base addresses.
- Study note: almost every source in this directory depends on it; it is the main compile-time hardware contract.

## `sources/bpf-next/arch/arm/mach-mv78xx0/pcie.c`
- PCIe host-controller support for up to eight ports. It discovers link-up ports, partitions the global PCIe memory and I/O apertures, programs MBUS windows, provides config-space read/write ops, fixes root-complex class codes, maps IRQs, and launches generic PCI probing through `pci_common_init()`.
- Dependencies: Orion PCIe helpers, MBUS window programming, legacy ARM PCI host plumbing. Risks/study notes: aperture sizing depends on `num_pcie_ports` through a fixed table; invalid counts panic; per-port config access is spinlock-protected; root bus can only host devices 0/1 locally.

## `sources/bpf-next/arch/arm/mach-mvebu/Kconfig`
- Declares the Marvell EBU family split across Armada 370/375/38x/39x/XP, Dove, and Kirkwood, with a common v7 bucket that selects SMP, suspend, coherency, clocks, IRQ, and cache support as needed.
- Study note: Kconfig carries many architecture-level contracts, especially which platforms use coherency fabric, SCU, TWD, or Orion legacy blocks.

## `sources/bpf-next/arch/arm/mach-mvebu/Makefile`
- Builds common system-controller/SoC-ID code for all MVEBU, plus Armada v7 SMP/coherency/PM code, Dove support, and Kirkwood support depending on config.
- Integration role: visible source layering matches the Kconfig split between generic MVEBU and v7-specific fabric/SMP logic.

## `sources/bpf-next/arch/arm/mach-mvebu/armada-370-xp.h`
- Tiny header exposing `armada_xp_secondary_startup()` and `armada_xp_smp_ops` when SMP is enabled.
- Integration role: used by DT board code to install SoC-specific SMP operations.

## `sources/bpf-next/arch/arm/mach-mvebu/board-v7.c`
- DT machine descriptors for Armada 370/XP, 375, 38x, and 39x. It initializes IRQs, SCU, coherency fabric, and MBUS; optionally reserves the first 10 KiB of each DRAM bank for bootloader DDR training overwrite; patches old I2C compatibles on early Armada XP revisions; and installs Armada XP SMP ops in `dt_fixup`.
- Dependencies: DT scanning/mapping, cache/SCU helpers, `coherency_init()`, `mvebu_mbus_dt_init()`, and SoC-ID lookup. Risks/study notes: the DDR training reservation is only compiled under `CONFIG_SUSPEND`; the I2C quirk mutates live device-tree properties at boot.

## `sources/bpf-next/arch/arm/mach-mvebu/coherency.c`
- Coherency-fabric support for Armada 370/XP/375/380. It maps fabric registers, exposes `set_cpu_coherent()` and `coherency_available()`, mutates MMIO mapping policy on Armada 375/380 to `MT_UNCACHED`, optionally marks PL310 nodes as `arm,io-coherent`, and registers bus notifiers that set `dev->dma_coherent = true` for new platform/PCI devices.
- Dependencies: DT compatible matching, low-level assembly helpers in `coherency_ll.S`, MBUS, PCI, SMP state, and SoC-ID logic. Risks/study notes: behavior is gated by `is_smp()`, so single-core cases do not get hardware I/O coherency here; the ioremap override is architecture-wide once installed.

## `sources/bpf-next/arch/arm/mach-mvebu/coherency.h`
- Header exporting coherency fabric state and APIs.
- Integration role: consumed by board/SMP/low-level assembly code.

## `sources/bpf-next/arch/arm/mach-mvebu/coherency_ll.S`
- Low-level assembly for enabling/disabling coherency and adding CPUs to the coherency SMP group. It can operate before the MMU is enabled by reading either `coherency_base` or `coherency_phys_base`, derives a CPU bitmask from MPIDR, and updates fabric registers with `ldrex/strex`.
- Study note: this code is explicitly written to work very early with no stack; the physical-address fallback relies on a relative literal at label `3:`.

## `sources/bpf-next/arch/arm/mach-mvebu/common.h`
- Public MVEBU header declaring restart, CPU reset/boot-address helpers, SoC-ID access, SCU-base getter, and PM suspend init.
- Integration role: shared contract across MVEBU board, SMP, PM, and reset code.

## `sources/bpf-next/arch/arm/mach-mvebu/cpu-reset.c`
- Maps the Armada CPU-reset block and exposes `mvebu_cpu_reset_deassert()`. Init prefers the modern `"marvell,armada-370-cpu-reset"` binding but falls back to an older PMSU binding with a warning.
- Dependencies: DT resource parsing and raw MMIO. Risks/study notes: global `cpu_reset_base` is optional; callers must handle `-ENODEV`/`-EINVAL` if the block is absent or too small.

## `sources/bpf-next/arch/arm/mach-mvebu/dove.c`
- DT machine descriptor for Marvell Dove. It prints a SoC banner, optionally initializes Tauros2, initializes MBUS without coherency, and calls `dove_init_pmu()`.
- Study note: Dove is structurally separate from Armada-v7 even though it lives under `mach-mvebu`.

## `sources/bpf-next/arch/arm/mach-mvebu/headsmp-a9.S`
- Secondary CPU entry point for Cortex-A9-based MVEBU SoCs. It sets endianness for BE8, calls `armada_38x_scu_power_up`, then jumps into generic `secondary_startup`.
- Integration role: this is the assembly bridge between SoC-specific power-up and normal ARM secondary boot.
