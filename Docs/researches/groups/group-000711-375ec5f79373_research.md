## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/SA-1100.h`
Massive SA-1100/SA-1110 hardware register map and bitfield catalog: chip selects, PCMCIA windows, serial blocks (UDC/UART/SDLC/HSSP/MCP/SSP), timers, PM/reset/test units, GPIO/IRQ/PPC, memory controller, DMA/LCD. It depends on `hardware.h` for `__REG`/`io_p2v` and on `bitfield.h` for `Fld` helpers; integration-wise it is the ABI-defining source for low-level drivers and board files, with main risks being revision-specific semantics, write-only/set-only bits, and macro-heavy timing/value builders that can hide off-by-one/divisor assumptions.

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/assabet.h`
Board-specific Assabet/Neponset definitions for SCR/BCR/BSR bits, GPIO aliases, and helpers to mutate the Board Control Register. Key symbols are `SCR_value`, `machine_has_neponset()`, `ASSABET_BCR_frob()`, and direct volatile mappings at `0xf1000000`; study the overlapping bit definitions (`CF_RST` vs `NGFX_RST`) and active-low comments carefully because misread polarity would change real hardware state.

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/bitfield.h`
Generic bitfield encoding/extraction helper header used throughout old SA1100 register macros. `Fld`, `FSize`, `FShft`, `FMsk`, `FAlnMsk`, `FInsrt`, and `FExtr` are the core API; risk is silent overflow/UB if field sizes hit word width, but in this subset it is the foundational convention for nearly every register-builder macro.

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/collie.h`
Collie handheld board header defining Scoop GPIO offsets, regular GPIO numbering, IRQ aliases, and Toshiba/UCB frontend GPIOs. It depends on `hardware.h` plus external Scoop/UCB macros, and its integration role is board glue for gpiolib/direct register users; risk is mixed numbering domains (`gpiolib` numbers vs `GPIO_GPIO()` masks) that are easy to confuse.

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/generic.h`
Thin include shim forwarding to `../../generic.h`. Its role is compatibility/include path normalization only; no local logic or risks beyond following the actual generic implementation elsewhere.

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/h3xxx.h`
Defines memory windows, GPIO numbers, and EGPIO lines for iPAQ H3100/H3600 class machines, plus `h3xxx_map_io()`/`h3xxx_mach_init()` prototypes. It depends on `hardware.h` for `GPIO_MAX` and SA1100 chip-select constants, and the main study point is the split between shared H3XXX EGPIO lines and H3600-only extensions.

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/hardware.h`
Core SA1100 I/O mapping header establishing physical-to-virtual register translation via `io_p2v()`/`io_v2p()`, `__REG`, and `__PREG`, then pulling in `SA-1100.h`. This is the architectural anchor for all register accesses; risks are that `IOMEM()` semantics differ between normal and uncompress contexts, and every direct macro dereference depends on this exact mapping formula.

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/irqs.h`
Defines SA1100 primary IRQ numbers, per-GPIO IRQs, board-reserved IRQ space, and `NR_IRQS` calculation with optional LoCoMo extension. Integration-wise it is the interrupt namespace shared by machine files and drivers; study the separation between controller IRQs (`IRQ_GPIO0_SC`) and demultiplexed GPIO IRQs (`IRQ_GPIO0`).

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/jornada720.h`
Tiny board interface for Jornada 7xx SSP/MCU protocol: command byte constants plus exported SSP helpers. It is consumed by `jornada720_ssp.c` and higher-level board drivers; risk is that protocol meanings are entirely hardware-specific and no validation layer exists here.

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/memory.h`
Describes SA1100 sparse memory layout assumptions and flush-area constants. Important configuration is `SECTION_SIZE_BITS=27` and fixed flush base addresses; integration role is architecture memory topology, with study focus on how sparsemem nodes intentionally align with physical bank spacing.

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/mtd-xip.h`
SA1100 XIP helper macros for MTD, exposing interrupt-pending and timebase sampling via `ICIP`, `ICMR`, and `OSCR`. It depends on `hardware.h` and relaxed MMIO reads; the notable risk is the crude `/4` counter-to-usec approximation, which is documented as crystal-specific.

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/neponset.h`
Minimal public interface for the Neponset daughterboard: NCR bit definitions and `neponset_ncr_frob()` helpers. Integration role is board-control access for other Assabet code; risk is that the helpers assume the runtime global driver state in `neponset.c` is already initialized.

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/reset.h`
Small reset-status API over `RCSR`, defining generic reset cause bits and `clear_reset_status()`. It depends on `hardware.h`; study note is that the abstract status names only partially map onto raw SA1100 `RCSR_*` naming and may hide platform-specific interpretation.

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/uncompress.h`
Early decompressor UART output support that probes UART3, then UART1, then UART2 for enabled transmit capability and emits bytes directly. It reuses SA1100 register offsets/macros with `IOMEM(x)` overridden to plain identity, and the main risk is that it assumes the bootloader has already initialized one port correctly.

## `sources/bpf-next/arch/arm/mach-sa1100/jornada720.c`
Jornada720 machine description: maps Epson framebuffer/control regions, registers SA1111/SSP/kbd/touchscreen platform devices, defines flash partitions/VPP control, and wires machine callbacks through `MACHINE_START`. Key integration points are `jornada720_init()`, `jornada720_map_io()`, `jornada720_mach_init()`, gpiod lookup tables, and `sa11x0_register_mtd()`; risks include hardcoded magic TUCR/GPIO clock toggling, board-doc-derived register values, and static flash partitioning.

## `sources/bpf-next/arch/arm/mach-sa1100/jornada720_ssp.c`
Board-specific SSP transport driver for Jornada’s MCU, layered on the generic SA1100 SSP core. Important symbols are `jornada_ssp_reverse()`, `jornada_ssp_byte()`, `jornada_ssp_inout()`, and the platform driver probe fallback path; risks include polling on raw GPIO10/GPIO25, ad-hoc timeout handling, and an `inline` exported symbol pattern that is unusual and worth verifying in build context.

## `sources/bpf-next/arch/arm/mach-sa1100/neponset.c`
Neponset board driver that ioremaps daughterboard registers, creates gpio-reg-backed gpiochips, demultiplexes one parent IRQ into Ethernet/USAR/SA1111 child IRQs, and instantiates child `sa1111` and `smc91x` platform devices. Key dependencies are Assabet detection, `gpio-reg`, chained IRQ APIs, and platform-device composition; biggest risks are global singleton state (`nep`), no error checking on several gpio init calls, and delicate level-triggered IRQ looping logic.

## `sources/bpf-next/arch/arm/mach-sa1100/pm.c`
SA11x0 suspend entry path that saves a narrow register set, programs resume address in `PSPR`, invokes `cpu_suspend()`, and restores GPIO/PPC/SDLC state after resume. Integration depends on `sleep.S`/`sa1100_finish_suspend`; study note is that only selected registers are preserved, so platform-dependent state must live elsewhere.

## `sources/bpf-next/arch/arm/mach-sa1100/sleep.S`
Low-level SA1110 suspend assembly sequence: lowers clocking, applies SDRAM controller workaround, manipulates `MDREFR`/`MDCNFG`/`MSC*`, then sets `PMCR_SF` and spins waiting for sleep. It depends heavily on macros from `hardware.h`/`SA-1100.h`; risks are extreme hardware/revision specificity and cacheline locality requirements explicitly documented in comments.

## `sources/bpf-next/arch/arm/mach-sa1100/ssp.c`
Generic PIO SSP support for SA11x0: interrupt handler, FIFO polling read/write/flush, enable/disable, save/restore state, and resource acquisition via `request_mem_region()` plus `request_irq()`. It is the shared backend consumed by board code like Jornada SSP; main risks are busy-wait timeouts, no locking inside helpers, and the hardware-availability check coupling SSP vs MCP pin mux state.

## `sources/bpf-next/arch/arm/mach-shmobile/Kconfig`
Top-level Renesas ARM SoC Kconfig menu selecting GIC, no-iomap, and DMA zone behavior, then enabling per-SoC objects via subordinate configs. Integration role is build-time feature gating; study the `ARCH_RCAR_GEN2` and `CONFIG_SUSPEND` paths because many later source files are conditionally compiled from them.

## `sources/bpf-next/arch/arm/mach-shmobile/Makefile`
Build manifest for SH-Mobile/R-Mobile support: common timer object, per-SoC setup objects, shared SMP stubs, suspend/PM, and `-march=armv7-a` for `setup-rcar-gen2.o`. It expresses object composition and conditional linkage; the main study point is how `cpu-y`, `smp-y`, and `obj-*` combine shared boot/SMP code across several SoC families.

## `sources/bpf-next/arch/arm/mach-shmobile/common.h`
Shared declarations for SH-Mobile boot vectors, SMP hooks, suspend ops, and late init helper. `shmobile_init_late()` is a thin wrapper around `shmobile_suspend_init()`, so this header is the cross-file contract tying timer/SMP/PM code together.

## `sources/bpf-next/arch/arm/mach-shmobile/emev2.h`
Single-symbol header exporting `emev2_smp_ops`. It is purely an interface boundary for `setup-emev2.c` and `smp-emev2.c`.

## `sources/bpf-next/arch/arm/mach-shmobile/headsmp-apmu.S`
APMU secondary CPU entry stub: call `secure_cntvoff_init`, then branch to common `secondary_startup`. Its role is a minimal boot trampoline for APMU-based systems, with no local branching beyond timer offset initialization.

## `sources/bpf-next/arch/arm/mach-shmobile/headsmp-scu.S`
SCU-based secondary CPU entry stub that clears this CPU’s power-status bits in the SCU register block, then falls into `secondary_startup`. Integration depends on being passed the SCU base in `r0`; the critical study point is its direct manipulation of the SCU power status register at offset `#8`.

## `sources/bpf-next/arch/arm/mach-shmobile/headsmp.S`
Shared boot-vector and per-CPU dispatch assembly for multiple SH-Mobile/R-Car variants. Important symbols are `shmobile_boot_vector`, optional `shmobile_boot_vector_gen2`, `shmobile_smp_boot`, `shmobile_smp_sleep`, and the `.bss` arrays `shmobile_smp_mpidr/fn/arg`; risks are reliance on physical reset-vector installation and MPIDR matching correctness.

## `sources/bpf-next/arch/arm/mach-shmobile/platsmp-apmu.c`
Implements SMP bring-up, hotplug, and suspend helpers for APMU-managed Cortex-A7/A15 systems, including DT parsing of APMU nodes and per-CPU power state sequencing. Key pieces are `apmu_power_on/off`, `shmobile_smp_apmu_boot_secondary()`, low-power A15 cache/coherency transitions, and optional suspend hook injection; risks are raw polling loops, per-cluster filtering by boot CPU only, and tight dependence on DT `cpus` phandles/resource layout.

## `sources/bpf-next/arch/arm/mach-shmobile/platsmp-scu.c`
SCU-specific SMP helper layer that installs boot hooks, ioremaps the SCU, enables coherency, and provides generic SCU-based hotplug kill/die operations. `shmobile_smp_scu_prepare_cpus()` is the central entry point; risk is that it assumes one SCU base and reuses it globally for all later hotplug operations.

## `sources/bpf-next/arch/arm/mach-shmobile/platsmp.c`
Very small common helper that updates per-CPU MPIDR/function/argument tables used by `headsmp.S`, flushing caches around writes. Integration role is shared state publication for all SH-Mobile SMP variants; the main subtlety is that ordering depends entirely on cache flushes and the zeroing of `shmobile_smp_fn[cpu]` first.

## `sources/bpf-next/arch/arm/mach-shmobile/pm-rcar-gen2.c`
R-Car Gen2 PM bootstrap code that copies a reset vector into on-chip SRAM, programs CA7/CA15 boot address registers, deasserts resets, and enables APMU suspend integration. Dependencies are DT CPU inspection, hardcoded reset register block `RST`, and shared boot-vector symbols; risks include reserved-memory alignment requirements, boot-ROM fallback logic, and privileged register assumptions.

## `sources/bpf-next/arch/arm/mach-shmobile/r8a7779.h`
Exports `r8a7779_smp_ops` only. It is a narrow header contract between setup and SMP implementation.

## `sources/bpf-next/arch/arm/mach-shmobile/rcar-gen2.h`
Single prototype header for `rcar_gen2_pm_init()`. Its role is just to connect PM initialization into the APMU path.

## `sources/bpf-next/arch/arm/mach-shmobile/regulator-quirk-rcar-gen2.c`
Boot-time quirk for certain R-Car Gen2 boards that share one IRQ line across multiple Dialog PMICs; it discovers matching DT nodes, detects shared IRQ phandles, and masks PMIC interrupts over I2C before drivers bind. Key integration points are the i2c bus notifier and `IRQC_MONITOR` polling; main risks are assuming all affected PMICs sit on the same I2C bus and that the quirk can safely tear itself down once IRQ2 deasserts.

## `sources/bpf-next/arch/arm/mach-shmobile/setup-emev2.c`
DT machine descriptor for Emma Mobile EV2, wiring in `emev2_smp_ops`, delay init, and late suspend init. It is simple registration glue; study focus is compatibility matching and callback selection, not local logic.

## `sources/bpf-next/arch/arm/mach-shmobile/setup-r7s72100.c`
DT machine descriptor for `renesas,r7s72100`, with trivial L2C aux settings and standard early/late hooks. It is pure machine registration with no local hardware programming.

## `sources/bpf-next/arch/arm/mach-shmobile/setup-r7s9210.c`
DT machine descriptor for `renesas,r7s9210`, structurally matching `setup-r7s72100.c`. One study note: the `DT_MACHINE_START` tag name is `R7S72100_DT`, which looks copied and could be confusing even if harmless.

## `sources/bpf-next/arch/arm/mach-shmobile/setup-r8a73a4.c`
Minimal DT machine descriptor for `renesas,r8a73a4`, using only `shmobile_init_late`. Its role is registration glue; there are no special init-time side effects here.

## `sources/bpf-next/arch/arm/mach-shmobile/setup-r8a7740.c`
R8A7740 machine support with custom IRQ routing and a MERAM erratum workaround. Key symbols are `r8a7740_meram_workaround()`, `r8a7740_init_irq_of()`, and the hardcoded interrupt controller/PFC register writes; risks are the SoC-specific magic values and transient `ioremap()` usage without explicit null handling in the IRQ path beyond simple flow.

## `sources/bpf-next/arch/arm/mach-shmobile/setup-r8a7778.c`
R8A7778 DT machine descriptor with a custom IRQ init routine that routes all interrupts to ARM and unmasks specific INTCS2 lines. It is straightforward platform bring-up glue; the hardcoded unmask values are the key study target.

## `sources/bpf-next/arch/arm/mach-shmobile/setup-r8a7779.c`
R8A7779 DT machine descriptor selecting `r8a7779_smp_ops` and programming INTCS2 routing/unmask registers. The important integration point is pairing this setup file with `smp-r8a7779.c`; risk is again SoC-specific fixed register values.

## `sources/bpf-next/arch/arm/mach-shmobile/setup-rcar-gen2.c`
Common DT machine support for R-Car Gen2 and RZ/G1, chiefly timer initialization: reset `CNTVOFF` if needed, derive counter frequency from DT/SoC rules, program the ARM global timer block, then call `of_clk_init()` and `timer_probe()`. Major dependencies are PSCI detection, `secure_cntvoff_init()`, CPG clock DT parsing, and the arch timer MMIO block; risk centers on secure-vs-nonsecure assumptions and fallback frequency heuristics.

## `sources/bpf-next/arch/arm/mach-shmobile/setup-sh73a0.c`
SH73A0 DT machine descriptor plus `sh73a0_generic_init()` L2X0 initialization when enabled. It is simple glue; study note is the specific `l2x0_init()` aux/mask values for this SoC.

## `sources/bpf-next/arch/arm/mach-shmobile/sh73a0.h`
Exports `sh73a0_smp_ops`. Pure interface header.

## `sources/bpf-next/arch/arm/mach-shmobile/smp-emev2.c`
Emma Mobile EV2 SMP implementation: writes the shared boot vector address into the SMU register and uses SCU-based common prep plus wakeup IPIs for secondaries. Integration hinges on `shmobile_smp_scu_prepare_cpus()` and fixed SMU/SCU addresses; risk is minimal error recovery if the SMU remap fails.

## `sources/bpf-next/arch/arm/mach-shmobile/smp-r8a7779.c`
R8A7779 SMP implementation combining SCU prep with SoC-specific power-up/down via `rcar_sysc_power_*_cpu()`. Key pieces are `r8a7779_smp_prepare_cpus()`, AVECR reset-vector programming, and the two-stage hotplug kill path; the study focus is the handoff between generic SCU shutdown confirmation and platform SYSC power control.

## `sources/bpf-next/arch/arm/mach-shmobile/smp-sh73a0.c`
SH73A0 SMP implementation that installs the reset vector through AP/SYSC registers and boots secondary CPUs via CPG wakeup/reset registers depending on current power state. It depends on SCU common code and hardcoded bases for CPG/SYSC/AP; risks are unvalidated `ioremap()` results in the boot path and magic register semantics.

## `sources/bpf-next/arch/arm/mach-shmobile/suspend.c`
Generic SH-Mobile suspend ops: enable CPU idle polling around suspend, use `cpu_do_idle()` for default `PM_SUSPEND_MEM`, and register the ops. It is intentionally minimal infrastructure that later platform code may override by mutating `shmobile_suspend_ops.enter`.

## `sources/bpf-next/arch/arm/mach-shmobile/timer.c`
Computes `preset_lpj` from the maximum `clock-frequency` of DT CPU nodes to get a safe worst-case delay calibration, then leaves real timer probing elsewhere. Its integration role is early delay setup; risk is deliberate overestimation on systems that clock CPUs below the maximum.

## `sources/bpf-next/arch/arm/mach-socfpga/Kconfig`
Kconfig for Intel/Altera SoCFPGA ARM platforms, selecting reset/GIC/L2C/SCU infrastructure and optional `SOCFPGA_SUSPEND`. It is build-time policy only; study the split between base platform enablement and suspend-specific OCRAM/self-refresh support.

## `sources/bpf-next/arch/arm/mach-socfpga/Makefile`
Build manifest for SoCFPGA: core machine file, SMP objects, optional suspend and ECC helpers. Integration role is straightforward object selection by `CONFIG_SMP`, `CONFIG_SOCFPGA_SUSPEND`, and EDAC configs.

## `sources/bpf-next/arch/arm/mach-socfpga/core.h`
Shared register offsets, reset bits, exported base pointers, OCRAM trampoline symbols, and suspend helper declarations for SoCFPGA. It is the central contract joining reboot, SMP, ECC, and suspend code; risk is that many globals (`sys_manager_base_addr`, `socfpga_cpu1start_addr`) must be initialized by `socfpga.c` before consumers run.

## `sources/bpf-next/arch/arm/mach-socfpga/headsmp.S`
Secondary CPU trampoline copied to address 0 so CPU1 can fetch a boot function pointer from a system-manager-defined location. It depends on RAM starting at physical 0 and on `socfpga_cpu1start_addr`; the comment explicitly flags that this approach is not portable to other memory maps.

## `sources/bpf-next/arch/arm/mach-socfpga/l2_cache.c`
Initializes L2 ECC for legacy and Arria10 SoCFPGA variants by finding DT nodes, mapping ECC control blocks, and optionally using the System Manager to clear/enable IRQ masking. Integration depends on `sys_manager_base_addr` for Arria10; main risk is that failure paths are logged but non-fatal, so ECC may silently stay disabled.

## `sources/bpf-next/arch/arm/mach-socfpga/ocram.c`
OCRAM ECC enablement for legacy and Arria10 SoCFPGA. The Arria10 path is more elaborate: disable ECC/interrupts, initialize memory through the hardware init block with polling, clear pending error bits, then re-enable; study `altr_init_memory_port()` and the small bit-manipulation helpers, with main risk being timeout-driven partial initialization.

## `sources/bpf-next/arch/arm/mach-socfpga/platsmp.c`
SoCFPGA SMP bring-up using a trampoline copied to physical 0, CPU1 reset toggling through reset manager registers, and SCU enablement from DT. Key split is legacy vs Arria10 boot (`socfpga_boot_secondary()` vs `socfpga_a10_boot_secondary()`), and the hotplug implementation is intentionally minimal WFI-only with no true power-down.

## `sources/bpf-next/arch/arm/mach-socfpga/pm.c`
Suspend-to-RAM support that allocates executable OCRAM from `mmio-sram`, copies the `socfpga_sdram_self_refresh` routine there using `fncpy`, and runs it inside `cpu_suspend()`. Dependencies include genalloc, `__arm_ioremap_exec`, and global `sdr_ctl_base_addr`; risk is that suspend capability entirely depends on OCRAM reservation and successful code relocation.

## `sources/bpf-next/arch/arm/mach-socfpga/self-refresh.S`
Assembly routine executed from OCRAM to enter/exit SDRAM self-refresh around `wfi`, returning loop counts in low/high 16-bit halves for entry/exit polling. It is tightly hardware-specific and assumes prior bootloader configuration of SDR controller low-power fields; the main study focus is the handshake on `LOWPWREQ`/`LOWPWRACK`.

## `sources/bpf-next/arch/arm/mach-socfpga/socfpga.c`
Core machine file for SoCFPGA and Arria10: maps system/reset/SDR manager bases from DT, initializes irqchip plus optional ECC and reset controller support, and implements warm/cold restart through reset manager control registers. `socfpga_sysmgr_init()` is the key initializer; risk is weak validation around DT node lookup and the unchecked cast/write of `cpu1-start-addr`.

## `sources/bpf-next/arch/arm/mach-spear/Kconfig`
Kconfig tree for ST SPEAr families, split into SPEAr13xx, SPEAr3xx, and SPEAr6xx with appropriate GIC/VIC/SCU/pinctrl selections. It is pure build configuration; study which families are mutually exclusive and which select DMA/clock primitives consumed later.

## `sources/bpf-next/arch/arm/mach-spear/Makefile`
Makefile selecting common restart/time support, SMP/hotplug objects for SPEAr13xx, and family/machine-specific source files including `pl080.o` for 3xx/6xx. Integration-wise it shows that SMP support exists only for SPEAr13xx in this subset.

## `sources/bpf-next/arch/arm/mach-spear/generic.h`
Shared SPEAr declarations for timer setup, mapping, restart, PL022/PL080 platform data, and SPEAr13xx SMP entry points. It is the interface layer tying SoC files to common infrastructure; note the global `spear_pen_release` used by assembly and hotplug paths.

## `sources/bpf-next/arch/arm/mach-spear/headsmp.S`
Secondary CPU holding-pen entry for SPEAr13xx: loop until `spear_pen_release` matches hardware CPU ID, re-enable coherency, then branch to `secondary_startup`. Integration depends on `spear_pen_release` living in globally visible memory; risk is the classic holding-pen fragility also acknowledged elsewhere.

## `sources/bpf-next/arch/arm/mach-spear/hotplug.c`
SPEAr13xx CPU hotplug low-power path: disable caches/coherency, spin in WFI until `spear_pen_release` matches, then restore coherency and optionally warn about spurious wakeups. It depends on the same holding-pen variable as SMP boot; study note is that this is CPU-local shutdown only, not platform power gating.

## `sources/bpf-next/arch/arm/mach-spear/misc_regs.h`
Tiny header exposing `DMA_CHN_CFG` at `MISC_BASE + 0x0A0` for SPEAr3xx DMA mux control. It is only a register alias layer used by `pl080.c`.

## `sources/bpf-next/arch/arm/mach-spear/pl080.c`
SPEAr-specific DMA request mux manager for the PL080 DMAC, serializing access to 16 muxed signals with a spinlock and reference counts. `pl080_get_signal()` programs two-bit selectors in `DMA_CHN_CFG`; risk is global static state with no bounds checking on `signal`, so correctness relies on valid `pl08x_channel_data`.

## `sources/bpf-next/arch/arm/mach-spear/pl080.h`
Prototype header for the PL080 signal allocation helpers. Pure interface, no additional logic.

## `sources/bpf-next/arch/arm/mach-spear/platsmp.c`
SPEAr13xx SMP core using the shared `spear_pen_release` holding-pen protocol, SCU enablement, and a SYSRAM boot address register write. Important symbols are `spear_write_pen_release()`, `boot_lock`, `spear13xx_secondary_init()`, and `spear13xx_boot_secondary()`; risks are explicitly called out in comments as “cargo culted” coherency-sensitive code.

## `sources/bpf-next/arch/arm/mach-spear/restart.c`
Platform restart handler: soft restart jumps to ROM with `soft_restart(0)`, while hard reset uses either SPEAr13xx system reset register or SP810 `sysctl_soft_reset()` on older families. It is simple but highly platform-specific reset plumbing.

## `sources/bpf-next/arch/arm/mach-spear/spear.h`
Address/mapping constant header for SPEAr families, defining physical and virtual bases for UART, DMA, sysctl, SRAM, SCU, L2CC, and related blocks. It is the hardware namespace underpinning the rest of the SPEAr sources; study note is that many macros are family-conditional and mix raw integers with `IOMEM()` values.

## `sources/bpf-next/arch/arm/mach-spear/spear1310.c`
Machine descriptor for SPEAr1310, adding a custom 16 MiB mapping for the RAS group, registering a `spear-cpufreq` platform device, and delegating common mapping/timer/restart/SMP hooks. The main local logic is the extra `map_desc`; risk is the hardcoded VA/PA static mapping contract.

## `sources/bpf-next/arch/arm/mach-spear/spear1340.c`
Machine descriptor for SPEAr1340, very similar to SPEAr1310 but without extra local mappings. It mainly registers `spear-cpufreq` and selects common SPEAr13xx init hooks.

## `sources/bpf-next/arch/arm/mach-spear/spear13xx.c`
Common SPEAr13xx support: static I/O mappings, L2X0 initialization with platform-tuned latencies/prefetch config, SoC-specific clock init dispatch, and timer parent-clock setup before `timer_probe()`. Key dependencies are external clock init functions and `VA_L2CC_BASE`; main risk is use of `BUG()` on missing clocks, making clock DT/registration failures fatal.

## `sources/bpf-next/arch/arm/mach-spear/spear300.c`
SPEAr300 machine file defining a large PL080 slave-channel mux table, auxdata for PL022/PL080, DT population, and common timer/restart hooks. Integration role is mostly DMA routing metadata; study the `muxval` split between default peripherals and `ras*` channels.

## `sources/bpf-next/arch/arm/mach-spear/spear310.c`
SPEAr310 machine file extending the SPEAr300 pattern with more UART DMA channels and per-UART `amba_pl011_data` wired through auxdata. It integrates PL080 DMA muxing with five extra UART instances; main risk is correctness of the static signal/mux assignment table, since collisions would only surface at runtime.
