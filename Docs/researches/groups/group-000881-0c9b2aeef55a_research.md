## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-shx3.c`
SH-X3 clock-tree registration for the legacy SH clock framework. It defines `extal_clk` as the external root clock, `pll_clk` with a fixed `x72` multiplier via `pll_recalc()`, FRQMR1-backed `div4_clks[]` for CPU/bus/DDR/peripheral domains, and `mstp_clks[]` for module stop gating on `MSTPCR0/1`; `lookups[]` exposes these names to drivers through `clkdev`. Dependencies are the SH clock helpers/macros (`SH_CLK_DIV4`, `SH_CLK_MSTP32`, `sh_clk_div4_register`, `sh_clk_mstp_register`) plus hard-coded register addresses. Main risk is board- or stepping-specific mismatch: clock rates, divisors, and MSTP bit assignments are all static, and `pll_clk` assumes an invariant multiplier.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/intc-shx3.c`
Tiny SH-X3 interrupt-controller glue focused on user interrupt masking and optional balancing. `irq_lookup()`/`irq_finish()` are compiled only with `CONFIG_INTC_BALANCING` and use `INTACK`/`INTACKCLR` to acknowledge routed interrupts, while `shx3_irq_setup()` registers `INTC_USERIMASK` at `arch_initcall` time. Dependencies are raw MMIO access and the SH INTC core (`register_intc_userimask`, `irq2evt`). Risk is that the file assumes exact MMIO semantics and returns `NO_IRQ_IGNORE` when `INTACK` bit 0 is clear, so any silicon deviation affects delivery.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/perf_event.c`
Implements SH-4A PMU support for Linux perf with two hardware counters. Important pieces are the raw/general event maps (`sh4a_general_events`, `sh4a_cache_events`), counter control helpers (`sh4a_pmu_read/enable/disable`), SH-X3-specific `PPC_PMCAT` relocation, and the `sh_pmu` descriptor registered in `early_initcall`. Dependencies are the arch perf infrastructure (`register_sh_pmu`, `struct sh_pmu`), boot CPU feature flags, and direct MMIO into undocumented counter blocks. Biggest risk is hardware ambiguity: comments explicitly note undocumented SH-X3 behavior, only two counters are exposed, raw event masks are narrow, and PMCAT clear bits must preserve emulator-reserved bits.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7722.c`
Minimal platform pin-function controller registration for SH7722. It contributes one MMIO resource range (`0xa4050100-0xa405018f`) and calls `sh_pfc_register("pfc-sh7722", ...)` at `arch_initcall`. Dependency surface is tiny: `struct resource`, `cpu/pfc.h`, and the generic SH PFC core. Risk is entirely in the fixed resource window; there is no validation or per-pin policy here.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7723.c`
Same pattern as SH7722, but for `pfc-sh7723` with resource window `0xa4050100-0xa405016f`. Its role is to publish the SoC-specific PFC MMIO region to the pinctrl/pfc subsystem during early arch init. Dependencies and risks are identical: hard-coded address map, no runtime probing, no functional logic beyond registration.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7724.c`
Registers the SH7724 PFC block as `pfc-sh7724` with a single MMIO resource `0xa4050100-0xa405016f`. Integration is through `sh_pfc_register()` in `plat_pinmux_setup()`, scheduled with `arch_initcall`. This file is pure board-description code; the only practical study point is confirming the resource range against the SoC PFC driver.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7734.c`
SH7734 PFC registration with two resource windows: one for the PFC block (`0xFFFC0000-0xFFFC011C`) and one for GPIO (`0xFFC40000-0xFFC4502B`). It binds those ranges to `pfc-sh7734`, so downstream pinmux and GPIO handling can share the same platform registration. Risk is slightly higher than the simpler pinmux files because GPIO and PFC spaces are both assumed and ordering may matter to the underlying driver.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7757.c`
Registers the SH7757 pinmux/PFC resource window `0xffec0000-0xffec008f` as `pfc-sh7757`. This is strictly an arch init handoff into the SH PFC core. Study note: the header comment says “B0 step,” so this may be stepping-specific even though the code has no runtime revision checks.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7785.c`
Single-range pinmux registration for SH7785 using `sh_pfc_register("pfc-sh7785", ...)`. The file’s only configuration is the MMIO window `0xffe70000-0xffe7008f`. Risk is low in code complexity and high in data correctness: any address mismatch breaks all pinctrl integration.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-sh7786.c`
Same registration pattern for `pfc-sh7786`, exporting `0xffcc0000-0xffcc008f` to the PFC core. There is no logic beyond resource declaration and `arch_initcall`. Study note: compare this window with the much larger interrupt and USB setup in `setup-sh7786.c` if tracing full SoC bring-up.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/pinmux-shx3.c`
Registers the SH-X3 prototype PFC block `0xffc70000-0xffc7001f` as `pfc-shx3`. This is an especially small resource window, suggesting prototype or minimal functionality. Risk is prototype fragility: naming and address layout may not match later silicon.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/serial-sh7722.c`
Board-specific serial pin setup hook for SH7722 SCIF. `sh7722_sci_init_pins()` only handles the port at `mapbase == 0xffe00000`, rewrites `PSCR`, and conditionally enables modem-control pin usage depending on `CRTSCTS`; `sh7722_sci_port_ops` exposes the callback to SCI platform data. Dependency is the SCI core’s `plat_sci_port_ops` contract plus raw access to the pin-sharing register. Risk is narrow hardware coupling: only one port is special-cased, and `PSCR` bitfield handling is opaque without the datasheet.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7343.c`
Full SH7343 platform bring-up file: it registers SCIF, I2C, UIO-exposed VPU/VEU/JPU engines, CMT/TMU timers, early devices, and the SoC interrupt controller description. Important symbols are the many `platform_device` blocks, `platform_resource_setup_memory()` placeholders for contiguous media memory, and the `intc_desc` built from `vectors`, `groups`, mask/prio/sense/ack tables. Dependencies are broad: platform bus, SCI, SH timers, UIO, INTC, `evt2irq()`, and arch early-device hooks. Risks are data-table correctness and maintenance burden; interrupt routing, MMIO sizes, and grouped priorities are all hand-authored, and placeholder UIO memory relies on later reservation logic.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7366.c`
Equivalent SoC setup for SH7366 with SCIF, I2C, USB host (`r8a66597_hcd`), UIO media blocks, timers, and a full interrupt-controller table. Notable differences from SH7343 are the USB host device with trigger-low IRQ flags, only one SCIF port, and `plat_mem_setup()` currently left as a TODO. Integration role is to publish all built-in peripherals and IRQ topology to generic drivers. Risks include the stubbed memory setup, static interrupt-priority tables, and reliance on `platform_resource_setup_memory()` for UIO buffers.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7722.c`
Large SH7722 bring-up file covering DMA engine topology, SCIF ports with `sh7722_sci_port_ops`, RTC, USB function, I2C, UIO multimedia blocks, timers, SIU audio, device registration, interrupt tables, and URAM NUMA-style bootmem setup. Key configuration lives in `sh7722_dmae_slaves`, channel tables, device arrays, `intc_desc`, and `plat_mem_setup()` registering node 1 at `0x055f0000-0x05610000`. Dependencies span DMA engine core, serial, UIO, timers, SIU, clock/event helpers, and many SoC headers. Main risks are static DMA request IDs and interrupt vectors, plus the fact that several UIO and SIU resources depend on external memory reservation and driver interpretation.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7723.c`
SH7723 platform description with six serial ports (SCIF plus SCIFA), VPU/VEU UIO devices, CMT/TMU0/TMU1 timers, RTC, USB host, I2C, early device registration, L2 cache enable, and a large INTC map. Important symbols are `l2_cache_init()` writing `RAMCR`, `sh7723_devices[]`, and the interrupt tables mapping numerous multimedia and DMA sources. Dependencies are similar to SH7722 but without DMA-engine registration in this file. Risks are hard-coded L2 cache enable with no feature probing, dense IRQ tables, and UIO placeholder memory regions.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7724.c`
Most feature-rich SH7724 bring-up: dual DMA engines with slave maps, six serial ports, RTC, dual I2C, multiple UIO blocks (VPU/VEU/BEU/JPU/SPU), timers, interrupt tables, L2 cache enable, and suspend/resume state save/restore for reset-standby. Standout symbols are the two `sh-dma-engine` devices, `sh7724_rstandby_state`, and the pre/post sleep notifier callbacks that snapshot BSC, INTC, RWDT, and clock registers. Dependencies include suspend notifier chains and low-level power-management semantics in addition to the usual platform subsystems. Main risks are extensive raw register save/restore code, stepping sensitivity, and comments like “Resource order important!” that imply non-obvious driver contracts.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7734.c`
SH7734 setup registers SCIF0-5, I2C0, three TMUs, RTC, early devices, and a complex interrupt-controller model that supports both internal peripherals and external IRQ/IRL pin modes. Important symbols are the many `DECLARE_INTC_DESC*` descriptors, `plat_irq_setup()`, and `plat_irq_setup_pins()` which flips controller state between IRQ and IRL modes by writing `INTC_ICR0` and mask registers. Dependencies are the SH INTC framework and precise external interrupt mode semantics. Risk is high around external pin-mode switching and static vector tables; the file also contains a suspicious `scif5` memory base identical to `scif3`, worth checking against the datasheet.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7757.c`
SH7757 board file registering SCIF2-4, TMU0, four DMA engines with different slave maps, SPI/RSPI, EHCI/OHCI USB, and a very large interrupt-controller description with support for IRQ and IRL modes on two pin banks. Key configuration is split across `sh7757_dmae{0..3}_slaves`, shared channel geometry, multiple `platform_device`s, and the layered INTC descriptors used by `plat_irq_setup_pins()`. Dependencies include DMA engine core, USB host drivers, SPI drivers, and the SH interrupt framework. Risks are mostly table-driven correctness: shared IRQ lines, huge interrupt-number space, and many RIIC DMA request IDs make silent miswiring plausible.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7763.c`
SH7763 setup for three SCIFs, RTC, OHCI and USB function devices, two TMUs, plus interrupt-controller configuration including external IRQ and IRL modes. Important symbols are the simple device array and the multi-descriptor INTC setup (`intc_desc`, `intc_irq_desc`, `intc_irl*`). Dependencies are standard platform-device APIs and USB OHCI platform data. Study note: compared with later SoCs, this file is lighter on multimedia devices but still uses grouped interrupt priorities and shared RTC/USBF vectors; those shared vectors are the main correctness risk.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7770.c`
SH7770 bring-up publishes ten SCIF ports and three TMU blocks, then defines a large interrupt topology covering timers, audio, graphics, DMA, SCIF groups, and external IRQ/IRL mode selection. Important symbols are the grouped interrupt abstractions (`TMU`, `DMAC`, `I2S`, `SRC`, `GFX3D`, `SPI`, `SCIF`, `BBDMAC`) and `plat_irq_setup_pins()` which switches between IRQ and IRL handling through `INTC_ICR0` and mask registers. Dependencies are mainly the SH INTC core and early-platform registration hooks. Risks: many SCIFs are coalesced into grouped interrupt IDs, which simplifies tables but can hide sub-source detail.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7780.c`
SH7780 setup registers two SCIFs, two TMUs, RTC, and two DMA engines, with `plat_early_device_setup()` conditionally clearing `SCSCR_CKE1` on `mach_is_sh2007()`. Important configuration is the differing DMA controller resource models: DMAC0 has DMARS, DMAC1 does not, and both expose “error_irq” entries using shared vectors rather than dedicated error vectors. Integration role is standard platform publishing plus interrupt-controller definition with external IRQ/IRL pin-mode switching. Risks are board-specific serial clock behavior, shared DMA IRQ semantics, and the note that the exposed DMA error vectors are not the real hardware error vectors.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7785.c`
SH7785 setup expands the SH7780 pattern to six SCIFs, two TMUs, dual DMA engines, interrupt-controller tables, and URAM node registration in `plat_mem_setup()`. Important pieces are the two DMA resource blocks, extensive vector/prio tables, and the dual-bank IRQ/IRL mode support (`IRQ_MODE_IRQ7654`, `IRQ_MODE_IRQ3210`, etc.). Dependencies remain the SH DMA engine, platform bus, and INTC core. Main risk is again table fidelity; there is also a mixed model where GPIO/FLCTL/PCI and serial priorities are tightly packed into flat registers.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7786.c`
SH7786 bring-up is more advanced: six SCIFs, four TMUs, one DMA engine, EHCI/OHCI, USB PHY initialization, SMP-aware interrupt register tables, subgroup-based SCIF1 IRQ demuxing, and dynamic replacement of `scif1_device` resources when individual sub-IRQs are discoverable. Notable symbols are `sh7786_usb_setup()`, the SMP-capable mask/prio tables using `INTC_SMP_BALANCING`, `sh7786_subgroups[]`, and `sh7786_devices_setup()` which both performs USB init and conditionally de-muxes SCIF1 before registering devices. Dependencies include SMP-aware INTC support, platform USB host drivers, and `intc_irq_lookup()`. Risks are substantial: manual USB PHY bring-up polling, dual early/full registration paths, and runtime mutation of platform resources based on interrupt lookup.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-shx3.c`
Prototype SH-X3 platform file registering selected SCIFs, two TMUs, interrupt topology, GPIO-based IRQ/IRL pin selection, and NUMA-like bootmem nodes for CPU-local URAM and CSM. The comment explicitly says SCIF2 is intentionally not registered because its INTEVT conflicts with FPU EXPEVT, so the platform avoids supporting that silicon defect. Dependencies include `gpio_request()` for pin muxing, SH INTC descriptors, and bootmem node setup. Risks are prototype-grade hardware quirks, especially the event overlap and duplicated `VIN0`/`VCORE0` vector value `0xb00`.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/smp-shx3.c`
Implements SH-X3 SMP hooks: CPU discovery, boot vector programming, IPI delivery/acknowledgement, and CPU hotplug preparation. Key symbols are `STBCR_REG/RESET_REG`, `ipi_interrupt_handler()`, `shx3_start_cpu()`, `shx3_send_ipi()`, and the exported `plat_smp_ops`; `register_shx3_cpu_notifier()` wires `shx3_cpu_prepare()` into CPU hotplug state. Dependencies are the generic Linux SMP/CPUHP layers, hard-coded IPI IRQ numbers (`104 + i`), and SH-X3 reset/standby registers. Risks are fixed assumptions about up to four CPUs, no runtime core-count probing, and direct use of boot vector/reset registers with minimal error handling.

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/ubc.c`
SH-4A on-chip user breakpoint controller support. It defines the UBC register layout, per-breakpoint enable/disable helpers, global active/triggered mask handling, and registers a `struct sh_ubc` after briefly enabling the optional `ubc0` clock and initializing the comparator blocks. Dependencies are the SH hardware-breakpoint core (`register_sh_ubc`), the common clock framework, and raw MMIO. Main risk is optional clock handling: `clk_get()` failure is tolerated by setting `ubc_iclk = NULL`, so correctness depends on `clk_enable/disable()` tolerating null or dummy clocks in this kernel configuration.

## `sources/bpf-next/arch/sh/kernel/cpu/shmobile/Makefile`
Very small build manifest for SH-Mobile backend power-management objects. It conditionally builds `pm.o` and `sleep.o` under `CONFIG_PM`, and `cpuidle.o` under `CONFIG_CPU_IDLE`. Integration role is purely build-time composition; study note is that no other objects are listed here, so this directory’s active surface in the provided subset is only PM/sleep-related.
