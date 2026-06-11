## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7206.c`
- Board/SoC setup for SH7206: defines the INTC vector/group/priority/mask tables, registers the controller in `plat_irq_setup()`, and instantiates platform devices for 4 SCIF ports, CMT, and MTU2S. Key symbols are `vectors[]`, `prio_registers[]`, `mask_registers[]`, `sh7206_devices[]`, and `plat_early_device_setup()`.
- Dependencies are the generic SH INTC framework, `sh-sci`, `sh-cmt-16`, and `sh-mtu2s` drivers. Early boot explicitly ungates CMT/MTU2 clocks via `STBCR3/4`; risk is that IRQ numbers and named timer IRQs are hard-coded SoC ABI, so any mismatch breaks driver binding or interrupt routing.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7264.c`
- SH7264 SoC description with a much larger interrupt map: 8 grouped SCIF instances, DMAC0-15, RTC, USB host, CMT, MTU2, and others. `groups[]` collapses per-port SCIF subinterrupts into priority groups, while each `scifN_resources[]` exposes four IRQ lines in driver-expected order.
- Integrates `sh-sci`, `sh-cmt-16`, `sh-mtu2`, `sh-rtc`, and `r8a66597_hcd`. `usb_port_power()` writes a fixed register value to `0xffffc0c2`; this is a boardless SoC-side power hook, so portability and sequencing are the main study risks.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7269.c`
- SH7269 setup is parallel to SH7264 but with different address map, more video/audio/RCAN/SDHI sources, and a different USB host MMIO base. Important data structures are again `vectors[]`, `groups[]`, `prio_registers[]`, `scif[0-7]_device`, `rtc_device`, and `r8a66597_usb_host_device`.
- Integration role is pure platform enumeration plus interrupt description; unlike SH7264 there is no USB port-power callback, only `r8a66597_platdata { .on_chip = 1, .endian = 1 }`. Risk areas are duplicated/odd vector values in `VDC4` entries and the dependence on exact four-IRQ ordering for SCIF resources.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/Makefile`
- Build manifest for SH-3 CPU support. It selects common entry/probe/setup objects, conditionally adds subtype setup/serial helpers, per-subtype clock backends, and SH7720 pinmux when `CONFIG_GPIOLIB` is enabled.
- Study point: the file encodes architecture composition rules, especially that `clock-y` is subtype-selected and `serial-sh770x.o`/`serial-sh7710.o`/`serial-sh7720.o` are paired with matching setup objects.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh3.c`
- Generic SH-3 clock ops backend; parses `FRQCR` to derive master/module/bus/CPU clocks using fixed divisor/multiplier tables. Exported entry point is `arch_init_clk_ops(struct sh_clk_ops **ops, int idx)`.
- Depends on the legacy SH clock framework (`struct clk`, `struct sh_clk_ops`) and `FRQCR` definitions from `asm/freq.h`. Risk is table/index coupling to bitfield layout; wrong `idx` silently leaves `*ops` unchanged.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7705.c`
- SH7705-specific clock parser using the same divisor tables as generic SH-3 but a different `FRQCR` layout. The four ops mirror master/module/bus/CPU recalculation paths.
- Integration is via the same `arch_init_clk_ops()` ABI, selected by the SH3 `Makefile`. Main study note is that only bit extraction changes, not the framework contract.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7706.c`
- SH7706 clock backend with its own `stc/ifc/pfc` tables and generic-style bit extraction from `FRQCR`. It computes module and master rates from the same encoded index.
- Dependencies and integration match other SH3 clock files. Risk is that unsupported bit patterns map to placeholder `1` divisors, so malformed hardware state yields plausible but wrong rates.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7709.c`
- SH7709 clock ops; mostly like SH7706, but `bus_clk_recalc()` has a special `0x0080` check and multiplies by `stc_multipliers[idx]` instead of dividing. This is the standout semantic difference.
- Integration remains the shared `arch_init_clk_ops()` hook. Study note: this file is a good reference for subtype-specific FRQCR quirks that cannot be abstracted by the generic SH3 backend.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7710.c`
- SH7710/SH7720-era clock backend using a single `md_table[]` for all master/module/bus/CPU scaling decisions. Bit slices are simple: low 3 bits for module/master, upper nibbles for bus/CPU.
- This is the simplest SH3 clock parser in the set. Risk is implicit table size trust: extracted values beyond the 7-element initialized range would index garbage, though hardware likely prevents this.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7712.c`
- SH7712 clock support with a split model: `multipliers[]` for master clock and `divisors[]` for module/CPU clocks. It exposes only three ops, so there is no separate bus clock handler here.
- Integration detail: callers must request only valid indices because `arch_init_clk_ops()` publishes a shorter op table than other subtypes. That reduced ABI surface is the main compatibility point to remember.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/entry.S`
- Core SH-3 low-level exception/interrupt entry code: TLB miss and page fault trampolines, register save/restore, stack switching, interrupt dispatch, and `vbr_base`. Key routines are `prepare_stack`, `save_regs`, `restore_regs`, `handle_exception`, and `handle_interrupt`.
- Depends on macros from `entry-macros.S` and shared code from `../../entry-common.S`, plus C handlers like `do_page_fault`, `do_IRQ`, and `handle_tlbmiss`. High-risk areas are banked-register/SR manipulation, delay-slot correctness, and hard-coded frame layout consumed by ptrace/signal/hibernate code.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/ex.S`
- Static exception dispatch table for SH-3/SH-4 vector slots. It aliases unsupported traps to `exception_error` based on config and lays out `exception_handling_table` at fixed offsets expected by `entry.S`.
- Integration role is ABI glue between vector numbers and handler entry symbols like `system_call`, `nmi_trap_handler`, and `breakpoint_trap_handler`. Study note: the `.balign 4096` padding matters because later code indexes this table by event code.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/pinmux-sh7720.c`
- Minimal SH7720 PFC registration stub. It declares one MMIO resource range and registers `"pfc-sh7720"` in `arch_initcall(plat_pinmux_setup)`.
- Depends on `sh_pfc_register()` from `cpu/pfc.h`. Low complexity, but it is the enabling point for all SH7720 GPIO/pinmux consumers.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/probe.c`
- SH-3 CPU/cache probe routine using cache address-array behavior to distinguish shadowed 128-entry vs 256-entry cache implementations, then populating `boot_cpu_data`. It also conditionally programs `CCR3_REG` for SH7705 cache size variants.
- Dependencies are cache register definitions and uncached/cached transition helpers. Risk is obvious: this probes by mutating cache metadata directly, so ordering and restore behavior are critical.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/serial-sh770x.c`
- Platform serial pin setup helper for SH770x SCIF/IRDA ports. `sh770x_sci_init_pins()` reprograms `SCPCR/SCPDR` to select pin function and optionally force RTS when hardware flow control is disabled.
- Exported integration surface is `struct plat_sci_port_ops sh770x_sci_port_ops`, referenced by setup files. Study note: comments reveal inverted semantics around RTS/CTS setup; read code rather than trust prose.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/serial-sh7710.c`
- Tiny port-mux helper for SH7710. It checks `uart_port.mapbase` and clears bits in `PACR/PBCR` to enable the correct serial pins.
- Integration is again through `plat_sci_port_ops`. Main risk is that address-based port identity is brittle but standard for these platform files.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/serial-sh7720.c`
- SH7720 serial pin configuration with separate paths for full RTS/CTS vs TX/RX-only mode. It toggles `PORT_PTCR` or `PORT_PVCR` based on `mapbase` for SCIF0/1.
- Depends on `cpu/gpio.h` port control register macros. Study note: this is a good example of serial driver/platform split, where the driver asks for pins and the SoC code encodes mux policy.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh3.c`
- Shared SH-3 IRQ controller support for external `IRQ0-5`. It defines separate descriptors for `IRQ0-3` and `IRQ4-5`, plus priority, acknowledge, and sense registers.
- `plat_irq_setup_pins()` only supports `IRQ_MODE_IRQ` and programs `INTC_ICR1_IRQLVL`; `plat_irq_setup_sh3()` registers the second descriptor. Risk is limited feature support: other modes `BUG()` immediately.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh7705.c`
- SH7705 platform setup combining local INTC vectors/priorities with platform devices for SCIF0/1, TMU, and RTC. It delegates external IRQ handling to shared SH3 code via `plat_irq_setup_sh3()`.
- Important integration details: SCIF ports use `sh770x_sci_port_ops` and `SCIx_SH7705_SCIF_REGTYPE`; RTC gets `RTC_CAP_4_DIGIT_YEAR`. Hard-coded `evt2irq()` mappings and split serial numbering (`scif0_device` uses event `0x900`) are the main things to track.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh770x.c`
- Consolidated setup for SH7706/7707/7708/7709 with heavy `#if` specialization. It conditionally emits interrupt vectors, priority registers, and platform devices based on configured subtype.
- Integration role is subtype fan-out without separate source files. Risk/study point: build-time config changes materially alter both the interrupt controller descriptor and the device list, so this file is only understandable together with Kconfig/Makefile selection.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh7710.c`
- SH7710/SH7712 setup: defines INTC tables for DMAC/SCIF/SIOF/etc. and registers SCIF0/1, TMU, and RTC devices. `plat_irq_setup()` registers the SoC-specific controller plus shared SH3 external IRQ support.
- Dependencies include `sh-sci`, `sh-tmu-sh3`, `sh-rtc`, and `evt2irq()`. Study note: `IPSEC` vector is `#ifdef CONFIG_CPU_SUBTYPE_SH7710`, so SH7712 reuses most of the file with a smaller interrupt surface.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh7720.c`
- SH7720/SH7721 setup is broader: serial, RTC, TMU, CMT, OHCI host, UDC, and a large SoC interrupt map in the same file. The first half enumerates devices; the second half declares the INTC descriptor.
- Integration highlights are `sh7720_sci_port_ops`, USB host/device platform devices, and `plat_irq_setup_sh3()` for external IRQ lines. Risk is the mixed concerns in one file: device enumeration and interrupt numbering must stay synchronized across multiple subsystems.

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/swsusp.S`
- SH-3 hibernation suspend/resume assembly. `swsusp_arch_resume` copies restore pages from `restore_pblist` then rebuilds CPU register state via `restore_regs`; `swsusp_arch_suspend` snapshots both banked register sets before calling `swsusp_save`.
- Strong dependency on frame layout and the helpers from `entry.S` (`save_low_regs`, `save_regs`, `restore_regs`). Risk is very high because bank switching and saved-stack layout must exactly match resume expectations.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/Makefile`
- Build manifest for SH-4: reuses SH-3 `entry.o`, `ex.o`, and optional `swsusp.o`, then adds SH-4-specific probe/common/FPU/SQ/perf/setup pieces. It also suppresses generic `clock-sh4.o` for SH4A builds.
- Study note: this file documents that plain SH-4 shares low-level trap entry with SH-3 while diverging in higher-level setup and clock code.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/clock-sh4.c`
- Generic SH-4 clock backend with simple `FRQCR` parsing for master, module, bus, and CPU clocks. It uses shared divisor tables and the same `arch_init_clk_ops()` publication model as SH-3.
- Dependencies are the legacy SH clock framework and `FRQCR`. Important difference from SH-3: `pfc_divisors` start at 2, so master clock multiplication semantics differ.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/fpu.c`
- SH-4 FPU state management and denormal-exception emulation path. `save_fpu()`/`restore_fpu()` move both FR banks via `frchg`; `ieee_fpe_handler()` decodes the trapped instruction stream and emulates select denormal operations using helpers from `softfloat.c`.
- Integrates with trap handling through `BUILD_TRAP_HANDLER(fpu_error)` and task state via `tsk->thread.xstate->hardfpu`. Risks are big-endian caveat, hand-decoded branch-delay semantics, and partial emulation limited to a subset of FP instructions.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/perf_event.c`
- PMU backend for SH7750-style performance counters with two hardware counters. It maps generic/cache perf events to raw PMCR codes and implements `read/enable/disable` hooks in `struct sh_pmu sh7750_pmu`.
- Dependencies are `register_sh_pmu()`, `boot_cpu_data.flags`, and MMIO PMCR/PMCTR registers. Study note: unsupported events are explicitly `-1`, so user-visible perf capability is intentionally sparse.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/probe.c`
- SH-4/SH-4A CPU probe reading `PVR/PRR/CVR` to classify CPU type, family, feature flags, and cache geometry. It also derives optional L2 cache parameters for SH-4A parts.
- Integration role is foundational `boot_cpu_data` population used by clocks, perf, cache, and platform code. Risk is the large switch over magic IDs; unknown revisions fall through with partially generic defaults.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/setup-sh7750.c`
- Setup for SH7091/SH7750-family SoCs: registers RTC, SCI/SCIF, TMU devices, and composes multiple interrupt descriptors for base interrupts, DMA variants, TMU3/4, IRLM, and PCI. Device registration is board-sensitive via `mach_is_rts7751r2d()`.
- Integration spans `sh-sci`, `sh-tmu`, `sh-rtc`, and the SH INTC framework. Study note: this file is a good example of subtype- and board-dependent registration intertwined with interrupt controller composition.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/setup-sh7760.c`
- SH7760 setup with a richer grouped interrupt controller and four serial-like devices (`SCIF0-2` plus SIM-as-SCI). `mask_registers[]` and `groups[]` are substantial because many sources are maskable in INTMSK registers.
- Platform devices expose four IRQ resources per SCIF port in driver order and a TMU block. Risk areas are the SIM port shim (`PORT_SCI` despite extra registers) and the custom `plat_irq_setup_pins()` IRLM handling.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/softfloat.c`
- Software floating-point primitives used by SH-4 denormal emulation: packing/unpacking IEEE formats, normalization, add/sub/mul/div for `float32/float64`, and conversion `float64_to_float32()`. It raises FPSCR-style exception flags via callbacks into `fpu.c`.
- Dependencies are minimal but semantic coupling to `float_rounding_mode()`/`float_raise()` is strong. Study note: this is not a full standalone libm replacement; it specifically supports the trap-recovery path for subnormal cases.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/sq.c`
- Full store-queue management API: remap/unmap physical ranges into SQ virtual space, flush SQ ranges, track allocations, and expose per-CPU sysfs control. Key symbols are `sq_remap()`, `sq_unmap()`, `sq_flush_range()`, `__sq_remap()`, and the `sq_mapping` list/bitmap allocator.
- Integrates with MMU vmalloc/ioremap on MMU builds and direct QACR programming otherwise. Risks include userspace-triggered sysfs remaps, reliance on nonstandard P4SEG behavior, and manual lifetime tracking of mappings.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/Makefile`
- Build manifest for SH-4A families. It selects subtype setup files, per-subtype clock and pinmux backends, SHX3 SMP/intc helpers, shared perf/UBC support, and optional GPIO pinmux.
- Study note: unlike SH3/SH4, most SH4A clocking is subtype-specific rather than generic, which explains the large number of `clock-sh*.o` files below.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7343.c`
- SH7343 clock tree description: root clocks (`r_clk`, `extal_clk`, optional `dll_clk`, `pll_clk`), DIV4/DIV6 derived clocks, many MSTP gates, and `clk_lookup` entries binding clocks to device IDs. `arch_clk_init()` selects PLL parent based on `PLLCR`.
- Dependencies are the SH legacy clock framework and device-name-based `clkdev` lookup. Risk is that enable-on-init flags encode boot assumptions; wrong defaults can leave essential blocks gated.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7366.c`
- Near-twin of SH7343 with a slightly different PLL rule (`div = 2` when PLL disabled), a narrower DIV4 mask for `DIV4_I`, and a different MSTP inventory. It still registers main clocks, dividers, and MSTP gates in `arch_clk_init()`.
- Integration is entirely through `clk_register`, `sh_clk_div4_register`, `sh_clk_div6_register`, and `sh_clk_mstp_register`. Study note: compare against SH7343 to see how Renesas reused the same framework with small SoC-specific register semantics.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7722.c`
- SH7722 clock tree adds three divider classes: normal DIV4, DIV4-enable (`IRDACLKCR`), and DIV4-reparent (`SCLKA/BCR`), plus MSTP clocks keyed by `HWBLK_*` enums from `cpu/sh7722.h`. `lookups[]` binds those hardware blocks to concrete device IDs.
- This file is a bridge between SoC-wide clock topology and per-driver names. Risk/study point: `HWBLK_NR` indexing is external ABI from the header, so enum drift would corrupt the clock-to-block mapping.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7723.c`
- SH7723 clock tree is more extensive: many `HWBLK_*` MSTP gates, dual TMUs, six SCIF clocks, IRDA/SIUA/SIUB reparented dividers, and a `MERAM` gate. PLL parent selection is the same DLL vs EXTAL autodetect pattern.
- Integration is again lookup-driven. Main risk is scale: the large `mstp_clks[]` and `lookups[]` tables must stay in sync with external driver naming conventions.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7724.c`
- SH7724 clock backend introduces two frequency-control registers (`FRQCRA/FRQCRB`), a KICK mechanism via `div4_kick()`, FLL-based parent selection, and DIV6 clocks with selectable parents (`SH_CLK_DIV6_EXT`). It also exposes external input clocks `sh7724_fsimcka_clk`, `sh7724_fsimckb_clk`, and `sh7724_dv_clki`.
- This is one of the most dynamic SH4A clock files. Study note: parent arrays are indexed by hardware source-select values, so sparse arrays with `NULL` entries are intentional and should not be compacted.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7734.c`
- SH7734 clock tree is simpler: `extal_clk`, a mode-pin-derived `pll_clk`, DIV4 clocks using `FRQMR1`, and MSTP gates across `MSTPCR0/1/3`. `MODEMR` bits decide whether PLL multiplies by 12 or 16.
- Dependencies include `asm/freq.h` register macros and `clkdev` device-name bindings. Risk is again hard-coded driver naming and the assumption that mode pins are readable and stable early.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7757.c`
- SH7757 clock description based on a mode-pin-selected PLL multiplier (`24` or `16`), a compact DIV4 set (`P/SH/I`), and a small MSTP table spanning SDHI, RIIC, TMU, SCI, USB, MMC, and RSPI.
- Integration uses standard lookup binding. Study note: `DIV4_P` is marked `CLK_ENABLE_ON_INIT` because host-PC-visible peripherals rely on it; that comment signals a platform contract, not just a performance choice.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7763.c`
- SH7763 mostly uses generic CPG clock init (`cpg_clk_init`) and publishes subtype-specific clock ops via `arch_init_clk_ops()`, then adds an extra derived `shyway` clock registered as an on-chip clock. `followparent_recalc` is used for CPU clock.
- Integration is split between generic CPG setup and this file’s lookup table. Risk is that it assumes `"master_clk"` already exists and is retrievable during `arch_clk_init()`.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7770.c`
- SH7770 is a minimal subtype-specific `arch_init_clk_ops()` implementation. It derives master/module/bus/CPU rates directly from `FRQCR` using simple divisor tables and no extra lookup registration.
- Study note: unlike later SH4A files, this one only supplies ops for the older clock framework rather than describing a full device clock tree.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7780.c`
- SH7780 similarly exports subtype-specific clock ops and additionally registers a `shyway` on-chip clock derived from `FRQCR` `cfc_divisors`. `arch_clk_init()` depends on `cpg_clk_init()` and a preexisting `"master_clk"`.
- Integration role is hybrid: generic CPG framework plus one extra named lookup. Main risk is hidden dependency ordering around `clk_get(NULL, "master_clk")`.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7785.c`
- SH7785 clock tree uses a mode-pin PLL (`36` or `72` multiplier), a wide DIV4 set (`I/U/SH/B/DDR/GA/DU/P`), and MSTP gates for SCI, SSI, HAC, MMCIF, FLCTL, TMU, SIOF, HSPI, and DMA/HUDI/GDTA.
- Integration is standard `clkdev` naming plus `sh_clk_div4_register`/`sh_clk_mstp_register`. Study note: several MSTP parents are `NULL`, meaning those gates are tracked without a defined rate lineage.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7786.c`
- SH7786 clock backend is close to SH7785 but changes PLL multiplier logic based on `sh_mv.mv_mode_pins()`, simplifies DIV4 inventory, and exposes MSTP gates for more SSI/I2C/TMU/PCIe/Ether/USB-style blocks.
- Integration remains lookup-driven. Risk is dependence on the machine-vector callback `sh_mv.mv_mode_pins()`; if board code does not provide it correctly, the entire clock tree is mis-scaled.
