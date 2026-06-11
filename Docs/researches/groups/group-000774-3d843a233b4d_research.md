## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_cpu.h`
Purpose: central BCM63xx SoC description header for CPU IDs, register-set base tables, and logical IRQ tables. Key symbols are `BCMxxxx_CPU_ID`, `enum bcm63xx_regs_set`, `enum bcm63xx_irq`, `__GEN_CPU_REGS_TABLE`, `__GEN_CPU_IRQ_TABLE`, `bcm63xx_regs_base`, and `bcm63xx_irqs`; it depends on Kconfig CPU-selection macros plus `IRQ_INTERNAL_BASE`, and integrates as the address/IRQ indirection layer every BCM63xx device driver uses. Risks/study: many unsupported blocks are encoded as `0xdeadbeef` or `0`, so callers must not touch absent resources; `__bcm63xx_get_cpu_id()` assumes `bcm63xx_cpu_id` matches enabled configs and hits `unreachable()` otherwise.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_cs.h`
Purpose: declares board/EBI chip-select programming helpers. Important APIs are `bcm63xx_set_cs_base`, `bcm63xx_set_cs_timing`, `bcm63xx_set_cs_param`, and `bcm63xx_set_cs_status`; integration role is low-level flash/PCMCIA/local-bus setup, likely via MPI registers. Risks/study: no flag definitions are present here, so correct semantics depend entirely on implementation and register constants elsewhere.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_enet.h`
Purpose: platform-data contract for BCM63xx Ethernet MAC and switch registration. Key symbols are `struct bcm63xx_enet_platform_data`, `struct bcm63xx_enetsw_platform_data`, `bcm63xx_enet_register`, `bcm63xx_enetsw_register`, and `bcm63xx_enetdmacreg()`; it depends on `linux/if_ether.h`, `bcm63xx_regs.h`, and `struct net_device` callback signatures, and integrates machine/board files with MAC/DMA drivers. Risks/study: many fields are SoC-shape sensitive (`dma_chan_width`, `dma_desc_shift`, internal-vs-external PHY, switch port count), so mismatches can break DMA layout or PHY probing.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_flash.h`
Purpose: tiny flash-device registration interface. Key configuration is the flash type enum (`PARALLEL`, `SERIAL`, `NAND`) plus `bcm63xx_flash_register()`, which integrates boot-medium detection with platform device creation. Risks/study: the header exposes no selector function or platform data, so flash type must come from implementation or strap/NVRAM logic elsewhere.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_hsspi.h`
Purpose: declaration for high-speed SPI controller registration. The only public symbol is `bcm63xx_hsspi_register()`, making this a narrow integration point from board init into the HSSPI driver. Risks/study: absence of init attributes or platform data suggests the implementation must derive everything from CPU tables and registers.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_pci.h`
Purpose: exports the runtime enable flag for BCM63xx PCI support. `bcm63xx_pci_enabled` is the only symbol and likely gates board/device setup paths around legacy PCI/PCMCIA-capable parts. Risks/study: global mutable state is easy to misuse if initialization ordering is unclear.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_pcmcia.h`
Purpose: PCMCIA platform-data declaration and registration API. `struct bcm63xx_pcmcia_platform_data` currently only carries `ready_gpio`, and `bcm63xx_pcmcia_register()` integrates board wiring into the PCMCIA host controller. Risks/study: minimal platform data implies many electrical details are fixed in implementation or inferred from SoC registers.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_spi.h`
Purpose: public registration hook for the standard SPI block. `bcm63xx_spi_register()` depends on `bcm63xx_io.h` and `bcm63xx_regs.h`, so the implementation is expected to use direct register access and SoC-specific register layouts. Risks/study: this SPI core has multiple hardware variants defined in `bcm63xx_regs.h`, so registration must select the right register geometry.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_uart.h`
Purpose: declares UART device registration by port index. `bcm63xx_uart_register(unsigned int id)` is the only entry point and integrates board init with UART0/UART1 exposure. Risks/study: callers need CPU-aware validation because some parts map `UART1` to `0`/absent in the CPU tables.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_usb_usbd.h`
Purpose: platform-data contract for BCM63xx USB device-mode controller registration. `struct bcm63xx_usbd_platform_data` exposes `use_fullspeed` and `port_no`, and `bcm63xx_usbd_register()` integrates board wiring and PHY selection with the USBD driver. Risks/study: the API assumes per-port registration on multi-PHY chips; wrong `port_no` or speed policy would misprogram straps/UTMI settings.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_gpio.h`
Purpose: BCM63xx GPIO init plus CPU-specific GPIO count query. `bcm63xx_gpio_count()` depends on `bcm63xx_get_cpu_id()` and encodes per-SoC line counts, integrating generic GPIO code with BCM63xx part differences. Risks/study: the default path returns `37` via `BCM6348`/fallback, so unknown CPU IDs silently inherit that count.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_io.h`
Purpose: defines BCM63xx physical windows and raw register-access macros. Important symbols are the PCI/PCMCIA base ranges, `BCM_REGS_VA`, `bcm_read*`/`bcm_write*`, `bcm_rset_*`, and convenience macros like `bcm_perf_readl`; it depends on `bcm63xx_regset_address()` from `bcm63xx_cpu.h` and integrates almost every BCM63xx low-level driver. Risks/study: these are direct volatile accesses with no barriers/accessor abstraction, so ordering/endian assumptions are implementation-critical.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_irq.h`
Purpose: defines BCM63xx global IRQ numbering bases shared by the CPU header. `IRQ_INTERNAL_BASE`, `IRQ_EXTERNAL_BASE`, and `IRQ_EXT_{0..3}` integrate SoC-local interrupt maps with Linux IRQ numbering. Risks/study: this file is small, but many macros in `bcm63xx_cpu.h` assume these exact base values.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_iudma.h`
Purpose: describes the generic integrated DMA descriptor format used by BCM63xx networking/USB paths. `struct bcm_enet_desc` plus `DMADESC_*` length/ownership/error masks define the ABI between software rings and hardware DMA engines. Risks/study: descriptor bit semantics vary slightly across cores (`ENETDMA_6345_DESC_SHIFT` lives elsewhere), so users must combine this with SoC-specific register definitions.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_nvram.h`
Purpose: exports NVRAM parsing helpers for board identity, MAC allocation, and PSI size. Public APIs are `bcm63xx_nvram_init`, `bcm63xx_nvram_get_name`, `bcm63xx_nvram_get_mac_address`, and `bcm63xx_nvram_get_psi_size`, integrating flash-stored vendor data with board/device setup. Risks/study: the name field may be non-null-terminated, and MAC allocation is stateful.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_regs.h`
Purpose: master BCM63xx register catalog covering PERF, TIMER, WDT, GPIO, Ethernet/DMA, USB, MPI/PCI, memory controllers, SPI, MISC, PCIE, and OTP. It defines hundreds of offsets/masks used by device implementations, and integrates directly with `bcm63xx_io.h` accessors plus platform registration/reset/clock code. Risks/study: this file mixes SoC-common and SoC-specific semantics, includes typos/fragile names like `USBD_EPNUM_TYPEMAP_DMACH_SHIFT` mismatch, and requires careful pairing with the right CPU variant and register-set base.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_reset.h`
Purpose: reset-control API for major BCM63xx cores. `enum bcm63xx_core_reset` names resettable blocks and `bcm63xx_core_set_reset()` is the integration point likely backed by `PERF_SOFTRESET_*` bits from `bcm63xx_regs.h`. Risks/study: not every enum member exists on every SoC, so implementation must map unsupported resets safely.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_timer.h`
Purpose: small timer service API on top of the BCM63xx timer block. It exposes callback registration, enable/disable, countdown programming, and `bcm63xx_timer_countdown()` for unit conversion; it integrates watchdog/timer registers with board or subsystem consumers. Risks/study: API shape implies a fixed small timer pool indexed by `id`, so resource exhaustion and callback lifetime matter.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/board_bcm963xx.h`
Purpose: board-description struct for BCM963xx machines. `struct board_info` binds expected CPU ID, device-presence bits, Ethernet/switch/USB platform data, LED GPIO descriptions, and PHY reset GPIOs, integrating board matching with per-device registration. Risks/study: bitfield-based feature flags and fixed `leds[5]`/`name[16]` sizes constrain extensibility.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/cpu-feature-overrides.h`
Purpose: hard overrides for Linux CPU feature probing on BCM63xx BMIPS-class parts. Key macros pin capabilities like TLB/cache/LLSC/cacheline sizes and conditionally suppress `cpu_has_dc_aliases` unless `CONFIG_SYS_HAS_CPU_BMIPS4350`; integration role is compile-time shaping of generic MIPS code paths. Risks/study: the file assumes all BCM63xx CPUs are close enough to one profile, so mixed-part support depends on Kconfig partitioning.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/ioremap.h`
Purpose: BCM63xx-specific fast-path `plat_ioremap` for internal register windows. `is_bcm63xx_internal_registers()` recognizes CPU-dependent physical MMIO ranges and maps them by identity, integrating the generic ioremap layer with BCM63xx fixed segments. Risks/study: detection is coarse range-based, so accidental overlap with non-register regions would be dangerous.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/irq.h`
Purpose: BCM63xx machine-local IRQ-space sizing for generic MIPS code. `NR_IRQS` is fixed at `128` and `MIPS_CPU_IRQ_BASE` at `0`, integrating the platform with the core IRQ subsystem. Risks/study: the ceiling must cover both internal and cascaded external sources declared elsewhere.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/spaces.h`
Purpose: BCM63xx address-space wrapper. It includes `asm/bmips-spaces.h` then generic spaces, integrating BMIPS-specific segment definitions with the generic MIPS memory layout. Risks/study: all behavior is inherited; the notable study point is include ordering.

## `sources/bpf-next/arch/mips/include/asm/mach-bmips/cpu-feature-overrides.h`
Purpose: minimal CPU feature overrides shared by BMIPS processors. It only asserts invariant properties like `cpu_has_vtag_icache = 0`, remote-store icache snooping, and MIPS32R1 ISA compatibility; integration role is narrowing generic probe behavior for BMIPS families. Risks/study: intentionally sparse, so platform-specific headers must override anything non-invariant.

## `sources/bpf-next/arch/mips/include/asm/mach-bmips/ioremap.h`
Purpose: BMIPS internal-register identity-mapping helper. `is_bmips_internal_registers()` treats addresses `>= 0xfff80000` as direct-mapped internal MMIO and is used by `plat_ioremap`/`plat_iounmap`. Risks/study: much simpler than BCM63xx and therefore assumes a single fixed internal-register aperture.

## `sources/bpf-next/arch/mips/include/asm/mach-bmips/spaces.h`
Purpose: BMIPS address-space wrapper with a note about avoiding BMIPS3300 SBR collisions. It includes `asm/bmips-spaces.h` before generic spaces, integrating BMIPS-specific segment layout with the generic memory model. Risks/study: behavior is mostly delegated to included headers.

## `sources/bpf-next/arch/mips/include/asm/mach-cavium-octeon/cpu-feature-overrides.h`
Purpose: Octeon CPU capability profile for MIPS64v2-class Cavium cores. It sets cacheline sizes, LL/SC usage policy, 64-bit/ISA features, `cpu_has_rixi` conditional on core type, and `MAX_DMA32_PFN`; integration role is compile-time specialization of core MM, atomics, and DMA assumptions. Risks/study: some macros depend on runtime state (`cpu_data[0].cputype`) or `CONFIG_SMP`, so this is not purely static.

## `sources/bpf-next/arch/mips/include/asm/mach-cavium-octeon/irq.h`
Purpose: Octeon IRQ-numbering map. `enum octeon_irq` defines CPU, CIU, watchdog, mailbox, PCI, TWSI, and timer IRQ ranges, with MSI expansion under `CONFIG_PCI_MSI`; integration role is the canonical IRQ namespace for Octeon interrupt controllers. Risks/study: numbering is sparse and partly computed by offsets, so consumers must not assume dense contiguous device IRQ blocks.

## `sources/bpf-next/arch/mips/include/asm/mach-cavium-octeon/kernel-entry-init.h`
Purpose: Octeon boot-entry assembly setup for CVMSEG sizing, control register tuning, errata workarounds, SMP secondary holding, and kexec final sync. It depends on CP0/Cavium-specific registers and bootloader ABI (`a0`-`a3` meanings), integrating early assembly startup with Octeon hardware requirements. Risks/study: this is highly hardware/stepping sensitive; several PRID-based workarounds and multi-core mailbox loops are easy regression points.

## `sources/bpf-next/arch/mips/include/asm/mach-cavium-octeon/mangle-port.h`
Purpose: Octeon port-I/O swizzle policy for endian-correct MMIO and I/O space access. Key helpers are `__should_swizzle_bits`, `__should_swizzle_addr`, `__swizzle_addr_*`, and `ioswab*`; integration role is adapting generic byte/word/long accessors to Octeon boot-bus and DID-dependent wiring. Risks/study: behavior differs sharply between big- and little-endian builds.

## `sources/bpf-next/arch/mips/include/asm/mach-cavium-octeon/spaces.h`
Purpose: Octeon-specific address-space overrides, mainly for 64-bit uncached/cached/IO bases. It sets `CAC_BASE`, `UNCAC_BASE`, and `IO_BASE` to the same high segment on 64-bit and then includes generic spaces. Risks/study: comment notes some Octeon II cores cannot handle `0xa8..`, explaining the nonstandard base choice.

## `sources/bpf-next/arch/mips/include/asm/mach-cobalt/cobalt.h`
Purpose: basic Cobalt board-ID and machine-control declarations. `cobalt_board_id`, `COBALT_BRD_ID_*`, `cobalt_machine_halt`, and `cobalt_machine_restart` integrate board detection with reboot/halt paths. Risks/study: the header is intentionally small; any board-specific behavior comes from the ID values.

## `sources/bpf-next/arch/mips/include/asm/mach-cobalt/cpu-feature-overrides.h`
Purpose: Cobalt CPU capability profile. It sets classic 32-bit MIPS feature flags, toggles `cpu_has_llsc` off for 64-bit builds, and fixes line sizes/inclusive-cache behavior, integrating generic kernel code with this older platform’s CPU assumptions. Risks/study: this header is intentionally conservative: no prefetch, no EJTAG, no DSP, no MIPS32/64 ISA generations.

## `sources/bpf-next/arch/mips/include/asm/mach-cobalt/irq.h`
Purpose: Cobalt IRQ layout spanning i8259, CPU interrupt lines, GT641xx cascade, serial, ethernet, and SCSI. It defines base offsets and includes `irq_gt641xx.h`, integrating board wiring with the Linux IRQ namespace. Risks/study: CPU IRQ numbers overlap device-function meaning by board type (`RAQ2_SCSI_IRQ` vs `ETH0_IRQ`), so machine model matters.

## `sources/bpf-next/arch/mips/include/asm/mach-cobalt/mach-gt64120.h`
Purpose: alias header for the GT64111/GT64120 host bridge base. `GT64120_BASE` is defined as `CKSEG1ADDR(GT_DEF_BASE)`, letting generic GT64xxx code compile against Cobalt naming. Risks/study: this is a compatibility shim, not a full register map.

## `sources/bpf-next/arch/mips/include/asm/mach-db1x00/bcsr.h`
Purpose: full CPLD/BCSR register contract for Alchemy DB/PB development boards. It defines base addresses, `enum bcsr_id`, offsets, board IDs, many board-specific bit meanings, and APIs `bcsr_init`, `bcsr_read/write/mod`, `bcsr_init_irq`, integrating board CPLD control with LEDs, PCMCIA, reset, power, and IRQ muxing. Risks/study: the same register bits mean different things on different boards, so callers must key off board type carefully.

## `sources/bpf-next/arch/mips/include/asm/mach-db1x00/irq.h`
Purpose: DB1x00 IRQ-count override. It undefines any inherited `NR_IRQS`, keeps `MIPS_CPU_IRQ_BASE` defaultable, and fixes total IRQ count at `152` for MIPS + Au1300 + CPLD lines. Risks/study: the comment documents the arithmetic and is the main integration clue.

## `sources/bpf-next/arch/mips/include/asm/mach-dec/cpu-feature-overrides.h`
Purpose: DECstation CPU feature matrix for both R3000 and R4x00 configurations. It sets a broad generic baseline then refines cache/LLSC/line-size/ISA details under `CONFIG_CPU_R3000` or `CONFIG_CPU_R4X00`; integration role is compile-time steering of generic kernel subsystems. Risks/study: mixed conditional blocks mean build config, not runtime probing, chooses the model.

## `sources/bpf-next/arch/mips/include/asm/mach-dec/mc146818rtc.h`
Purpose: DECstation RTC accessor layer for the attached Dallas DS1287-style device. It exposes `RTC_PORT`, `RTC_IO_EXTENT`, `CMOS_READ`, and `CMOS_WRITE` against `dec_rtc_base`, integrating generic RTC code with DEC’s 4-byte spacing and platform slot sizing. Risks/study: `RTC_IRQ` is undefined here on purpose, so interrupt hookup comes from elsewhere.

## `sources/bpf-next/arch/mips/include/asm/mach-generic/cpu-feature-overrides.h`
Purpose: empty placeholder for machines that do not need compile-time CPU feature overrides. Integration role is purely include-graph stability. Risks/study: if a platform relies on this header alone, generic runtime probing must be sufficient.

## `sources/bpf-next/arch/mips/include/asm/mach-generic/floppy.h`
Purpose: generic PC-style floppy helper layer for MIPS. It provides FDC port access, DMA/IRQ wrappers, buffer allocation, and a default drive-type policy, integrating the floppy driver with generic MIPS DMA and IRQ APIs. Risks/study: there is a duplicated `#define fd_free_irq()` after the inline function, which is harmless but sloppy and worth noting.

## `sources/bpf-next/arch/mips/include/asm/mach-generic/ioremap.h`
Purpose: default no-op platform ioremap hooks. `plat_ioremap()` always returns `NULL` and `plat_iounmap()` always returns `0`, integrating with generic ioremap when no machine-specific direct-map shortcut exists. Risks/study: platforms requiring special MMIO identity mapping must override this.

## `sources/bpf-next/arch/mips/include/asm/mach-generic/irq.h`
Purpose: generic IRQ-space defaults for MIPS machines. It provides default `NR_IRQS`, `I8259A_IRQ_BASE`, and `MIPS_CPU_IRQ_BASE` policies keyed by config, integrating board headers with the core IRQ subsystem. Risks/study: board headers often override these macros before including this file.

## `sources/bpf-next/arch/mips/include/asm/mach-generic/kernel-entry-init.h`
Purpose: default empty early-boot assembly hooks. `kernel_entry_setup` and `smp_slave_setup` are defined as no-ops so head.S can include machine hooks uniformly. Risks/study: machine ports with special EVA/TLB/SMP requirements must override this header.

## `sources/bpf-next/arch/mips/include/asm/mach-generic/kmalloc.h`
Purpose: generic DMA alignment override for noncoherent systems. It sets `ARCH_DMA_MINALIGN` to `128` when `CONFIG_DMA_NONCOHERENT` is enabled, integrating slab allocation with worst-case DMA hardware requirements. Risks/study: the comment explicitly calls this “total overkill” but safe.

## `sources/bpf-next/arch/mips/include/asm/mach-generic/mangle-port.h`
Purpose: default I/O swizzle policy for port space accesses. It defines identity address swizzling and value/byte-order conversion macros, with alternate behavior under `CONFIG_SWAP_IO_SPACE`; integration role is shared support for `in*`/`out*` style accesses on platforms with bus-endian mismatches. Risks/study: consumers must choose `ioswab*` vs `__mem_ioswab*` correctly depending on whether value or byte-address preservation matters.

## `sources/bpf-next/arch/mips/include/asm/mach-generic/mc146818rtc.h`
Purpose: generic PC-style RTC accessors. `CMOS_READ` and `CMOS_WRITE` drive index/data ports `0x70/0x71`, integrating generic RTC code with legacy AT-compatible hardware. Risks/study: simple but assumes standard I/O-port RTC wiring.

## `sources/bpf-next/arch/mips/include/asm/mach-generic/spaces.h`
Purpose: core MIPS address-space layout defaults for 32-bit and 64-bit machines. It defines `PHYS_OFFSET`, `CAC_BASE`, `UNCAC_BASE`, `IO_BASE`, `MAP_BASE`, `HIGHMEM_START`, conversion helpers, and `PAGE_OFFSET`, integrating all machine memory models with the generic kernel MM code. Risks/study: many machine headers override subsets of these macros before inclusion, so include order is significant.

## `sources/bpf-next/arch/mips/include/asm/mach-generic/topology.h`
Purpose: pass-through inclusion of generic topology definitions. Integration role is providing a machine header path even when no platform-specific NUMA/topology policy exists. Risks/study: no local logic.

## `sources/bpf-next/arch/mips/include/asm/mach-ingenic/cpu-feature-overrides.h`
Purpose: Ingenic/JZ4740-style CPU feature profile. It hard-codes TLB/cache/watch/LLSC/MIPS32R1 capabilities and cacheline sizes, integrating generic MIPS code with this embedded core. Risks/study: naming still references JZ4740 specifically, and the file does not describe broader SoC variation.

## `sources/bpf-next/arch/mips/include/asm/mach-ip22/cpu-feature-overrides.h`
Purpose: IP22 CPU feature baseline for a family with multiple processors. It sets only common-denominator properties and leaves some capabilities to other probe paths, integrating generic code with SGI Indy/Indigo2-class expectations. Risks/study: comments explicitly note some fields would need changing for other CPUs like R8000.

## `sources/bpf-next/arch/mips/include/asm/mach-ip22/spaces.h`
Purpose: IP22 physical memory offset override. It sets `PHYS_OFFSET` to `0x08000000` before pulling in generic spaces, integrating SGI IP22’s RAM placement with the kernel memory map. Risks/study: otherwise fully inherited behavior.

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/cpu-feature-overrides.h`
Purpose: full feature profile for IP27’s R10000-family processors. It sets extensive capability macros, line sizes, and 64-bit/cache properties, integrating generic MM/atomic/cache code with SGI Origin-class hardware. Risks/study: strongly assumes homogeneous R1x000 CPUs.

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/irq.h`
Purpose: IP27 IRQ-space sizing and named HUB interrupt bases. It sets `NR_IRQS`, includes generic IRQ defaults, and defines HUB pending/timer/base offsets, integrating SGI HUB interrupt routing with Linux IRQ numbering. Risks/study: the split between CPU and HUB IRQ spaces is important for interrupt-controller code.

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/kernel-entry-init.h`
Purpose: IP27 early assembly setup, especially TLB wiring for mapped kernels and SMP slave relocation. `MAPPED_KERNEL_SETUP_TLB`, `kernel_entry_setup`, and `smp_slave_setup` depend on SN/NASID macros and kernel-directory structures, integrating boot-time address translation with NUMA node-local memory. Risks/study: this is highly platform-specific assembly and very sensitive to CONFIG_MAPPED_KERNEL.

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/mangle-port.h`
Purpose: IP27 port-swizzle policy. It uses XOR address adjustments for byte/word accesses and standard little-endian value mangling for memory-style transfers, integrating IO port semantics with SGI hardware byte-lane layout. Risks/study: unlike the generic header, address swizzling is always active for subword accesses.

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/mmzone.h`
Purpose: NUMA node data structures for IP27. It defines `pa_to_nid`, `struct hub_data`, `struct node_data`, `__node_data[]`, and `hub_data(n)`, integrating page allocator state with SGI HUB/node-local metadata. Risks/study: this is a foundational ABI between MM and SGI SN support.

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/spaces.h`
Purpose: IP27-specific 64-bit segment bases using R10000 uncached attributes. It defines `HSPEC_BASE`, `IO_BASE`, `MSPEC_BASE`, `UNCAC_BASE`, `CAC_BASE`, `TO_MSPEC`, `TO_HSPEC`, and forces `HIGHMEM_START` to `~0UL`, integrating SGI UV-like memory access modes with the generic spaces layer. Risks/study: only meaningful on 64-bit.

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/topology.h`
Purpose: NUMA topology API for IP27. It defines `struct cpuinfo_ip27`, `cpu_to_node`, `cpumask_of_node`, `cpumask_of_pcibus`, and `node_distance`, integrating scheduler/topology code with SGI NASID-based placement. Risks/study: PCI-bus affinity depends on external `pcibus_to_node()` implementation.

## `sources/bpf-next/arch/mips/include/asm/mach-ip28/cpu-feature-overrides.h`
Purpose: IP28 CPU feature profile for R10000-family systems. It sets conservative capability macros, 64-bit/cache behavior, and disables LL/SC, integrating generic code with SGI IP28 CPU assumptions. Risks/study: comments note `cpu_has_dc_aliases` deserves probe-time handling.

## `sources/bpf-next/arch/mips/include/asm/mach-ip28/spaces.h`
Purpose: IP28 RAM offset override. It sets `PHYS_OFFSET` to `0x20000000` before including generic spaces. Risks/study: otherwise inherits standard MIPS space behavior.

## `sources/bpf-next/arch/mips/include/asm/mach-ip30/cpu-feature-overrides.h`
Purpose: IP30/Octane CPU feature profile for R1x000 processors. It enumerates broad MIPS64/cache capability macros and line sizes, integrating generic kernel subsystems with Octane-class CPU behavior. Risks/study: it assumes the supported R10k/R12k/R14k variants are close enough for one profile.

## `sources/bpf-next/arch/mips/include/asm/mach-ip30/kernel-entry-init.h`
Purpose: minimal IP30 early-boot hooks. `kernel_entry_setup` is empty and `smp_slave_setup` only loads `gp` from `a0`, integrating head.S with a simple SMP bootstrap ABI. Risks/study: the SMP entry contract is encoded only by that register move.

## `sources/bpf-next/arch/mips/include/asm/mach-ip30/mangle-port.h`
Purpose: IP30 port-swizzle policy. It XOR-swizzles byte/word addresses and uses standard little-endian memory conversion macros, integrating ISA/PCI I/O accesses with Octane hardware. Risks/study: nearly identical in spirit to IP27/IP32 but as a separate machine-specific contract.

## `sources/bpf-next/arch/mips/include/asm/mach-ip30/spaces.h`
Purpose: IP30 address-space overrides. It sets `PHYS_OFFSET` to `0x20000000` and a 64-bit `CAC_BASE`, then includes generic spaces. Risks/study: comment explains the physical-memory offset is 512MB.

## `sources/bpf-next/arch/mips/include/asm/mach-ip32/cpu-feature-overrides.h`
Purpose: IP32 CPU feature profile with a notable LL/SC exception for 64-bit R5000/Nevada. It fixes common capabilities and leaves many CPU-family specifics to generic code, integrating O2-class hardware with core MIPS logic. Risks/study: the LL/SC disable is explicitly a correctness workaround for XKPHYS uncached behavior.

## `sources/bpf-next/arch/mips/include/asm/mach-ip32/kmalloc.h`
Purpose: IP32 DMA alignment tuning. It sets `ARCH_DMA_MINALIGN` to `32` for R5000/RM7000 and `128` otherwise, integrating slab allocation with CPU cacheline/DMA constraints. Risks/study: small, but impacts all DMA buffer allocations.

## `sources/bpf-next/arch/mips/include/asm/mach-ip32/mangle-port.h`
Purpose: IP32 I/O swizzle policy. It XOR-swizzles subword addresses and uses standard `cpu_to_le*` memory conversion helpers, integrating port I/O with O2 bus byte-lane behavior. Risks/study: same conceptual contract as other SGI machine headers.

## `sources/bpf-next/arch/mips/include/asm/mach-jazz/floppy.h`
Purpose: Jazz-specific floppy access layer using memory-mapped FDC and Jazz DMA (`vdma_*`). It wraps register accesses, DMA programming, IRQ request/free, and bounce-buffer allocation, integrating the floppy driver with Jazz hardware. Risks/study: `fd_request_dma()` always returns `0`, so resource arbitration is assumed external/nonexistent.

## `sources/bpf-next/arch/mips/include/asm/mach-jazz/mc146818rtc.h`
Purpose: Jazz RTC accessor layer. `CMOS_READ`/`CMOS_WRITE` use standard index port `0x70` plus memory-mapped data at `JAZZ_RTC_BASE`, integrating generic RTC code with Jazz board wiring. Risks/study: mixed I/O-port and MMIO access is the main platform-specific detail.

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/falcon/cpu-feature-overrides.h`
Purpose: Lantiq Falcon CPU feature profile. It sets MIPS32r2/DSP/MT/VINT/VEIC capabilities and cacheline sizes, integrating generic kernel code with the Falcon core. Risks/study: compared with older embedded profiles, this one enables more advanced interrupt and DSP features.

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/falcon/falcon_irq.h`
Purpose: raw Falcon interrupt-number layout. It defines IM block bases, offset math, `INT_NUM_EXTRA_START`, and `MAX_IM`, integrating Falcon’s multi-IM interrupt controller with higher-level IRQ code. Risks/study: numbering starts at `8`, reserving the first MIPS CPU IRQ slots.

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/falcon/irq.h`
Purpose: Falcon machine IRQ-space definition. It sets `NR_IRQS` to `328`, includes `falcon_irq.h`, then generic IRQ defaults. Risks/study: the large count reflects multiple interrupt modules plus extras.

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/falcon/lantiq_soc.h`
Purpose: Falcon SoC identity, early-console, register-base, and pinctrl/sysctl interface header gated by `CONFIG_SOC_FALCON`. It defines chip IDs/types, boot-source flags, global membase pointers/macros, pinctrl GPIO range hooks, and a forced `LTQ_EBU_PCC_ISTAT = 0`, integrating Falcon-specific drivers and early boot code with common Lantiq support. Risks/study: many macros dereference KSEG1 addresses directly, so they are only valid very early or for always-mapped regions.

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/lantiq.h`
Purpose: common Lantiq register-access, IRQ, clock, boot-source, and resource-range definitions. It exports `ltq_r32`/`ltq_w32`, EBU helpers, irq mask/unmask APIs, clock getters, and SoC query hooks, integrating many Lantiq machine ports under one common ABI. Risks/study: `ltq_ebu_membase` and `ebu_lock` are global shared state, so lock discipline matters.

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/lantiq_platform.h`
Purpose: tiny shared platform-data header for Lantiq Ethernet drivers. `struct ltq_eth_data` carries a MAC address and `mii_mode`, integrating board code with net driver registration. Risks/study: `struct sockaddr` is used as a MAC container, which is functional but a little awkward.

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/xway/irq.h`
Purpose: XWAY machine IRQ-space definition. It sets `NR_IRQS` to `256`, includes `lantiq_irq.h`, then generic IRQ defaults. Risks/study: actual interrupt block numbering lives in the companion header.

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/xway/lantiq_irq.h`
Purpose: raw XWAY interrupt-number layout. It defines IM0-IM4 bases, `LTQ_DMA_CH0_INT`, and `MAX_IM`, integrating XWAY interrupt controller hardware with Linux IRQ numbering. Risks/study: like Falcon, this is numbering-only and assumes higher layers know controller semantics.

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/xway/lantiq_soc.h`
Purpose: XWAY/VR9/AR10/GRX/etc. SoC identity and common early register definitions, gated by `CONFIG_SOC_TYPE_XWAY`. It provides chip IDs/types, boot-select encodings, CGU/EBU helpers, early UART base, PMU hooks, VMMC access, and some watchdog/MPS constants, integrating platform code with common Lantiq drivers. Risks/study: this header aggregates many SoC generations, so callers must branch on `ltq_soc_type()`/chip ID carefully.

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/xway/xway_dma.h`
Purpose: DMA descriptor/channel ABI for Lantiq XWAY. It defines descriptor format/masks, `struct ltq_dma_channel`, port enums, and DMA control APIs, integrating network/crypto/etc. drivers with the shared DMA engine. Risks/study: descriptor ownership/completion bits are raw hardware ABI, so ring-management bugs here would be severe.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/cpu-feature-overrides.h`
Purpose: Loongson2E/2F CPU feature profile. It sets 64-bit/cache/LLSC/watch/TLB characteristics consistent with legacy Loongson2 cores, integrating generic MIPS code with these CPUs. Risks/study: sparse compared with newer Loongson64 headers; feature assumptions come from older probe behavior.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/cs5536/cs5536.h`
Purpose: major register/MSR/BAR catalog for the CS5536 southbridge used on some Loongson2 systems. It defines MSR base builders, virtual PCI BAR ranges, module register IDs, and lots of block-specific constants, integrating low-level chipset code with MSR and VSM-backed device configuration. Risks/study: this is a hardware ABI header; mistakes in BAR/MSR programming could break IDE/USB/GPIO/ACPI globally.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/cs5536/cs5536_mfgpt.h`
Purpose: CS5536 MFGPT timer support declarations and constants. It conditionally exposes setup/enable/disable functions, defines `MFGPT_TICK_RATE`, `COMPARE`, and register offsets based on `mfgpt_base`, integrating timekeeping/clocksource code with the southbridge timer. Risks/study: the `COMPARE` calculation ties directly to `HZ`, so timing precision depends on that build-time constant.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/cs5536/cs5536_pci.h`
Purpose: VSM-mediated PCI configuration ABI for CS5536 functions. It declares per-function config read/write helpers, interrupt numbers, virtual PCI IDs/class codes/BAR layouts, and expansion registers, integrating Linux PCI emulation/probing with chipset virtualization. Risks/study: many IDs are synthesized rather than hardware-discovered, so consistency with implementation is critical.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/cs5536/cs5536_vsm.h`
Purpose: typedefs and helper declarations for CS5536 Virtual Support Module accessors. It defines read/write function pointer types and `DECLARE_CS5536_MODULE(name)` to declare per-function VSM accessors, integrating chipset modules with shared PCI emulation code. Risks/study: very small, but central to abstracting per-function register access.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/loongson.h`
Purpose: broad platform header for Loongson2EF systems, covering reboot/bootloader hooks, IRQ dispatch, memory/env init, PM, MMIO layout, PCI config registers, ICU bits, and optional address-window control. It exports many global symbols (`cpu_clock_freq`, `memsize`, `highmemsize`, PCI/ICU macros, address-window helpers), integrating machine setup, PCI, interrupts, and power management. Risks/study: this is a dense hardware catalog; direct register macros and address-window configuration are especially ABI-sensitive.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/machine.h`
Purpose: compile-time machine-type selector macros for Loongson2EF builds. It maps selected configs to `LOONGSON_MACHTYPE`, integrating kernel build configuration with machine identification. Risks/study: if multiple configs overlap, the later definition wins.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/mem.h`
Purpose: memory-layout constants for Loongson2E/2F. It defines `LOONGSON_HIGHMEM_START` and MMIO span endpoints based on CPU variant, integrating platform memory discovery with generic highmem and resource handling. Risks/study: the 2E vs 2F split is purely compile-time.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/pci.h`
Purpose: Loongson2EF PCI host constants. It exports `loongson_pci_ops`, IO start offset, and either address-window-based or PCIMAP-based PCI memory aperture definitions, integrating the platform PCI host bridge with generic PCI code. Risks/study: behavior diverges sharply depending on `CONFIG_CPU_SUPPORTS_ADDRWINCFG`.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/spaces.h`
Purpose: Loongson2EF cached-segment override for 64-bit builds. It sets `CAC_BASE` then includes generic spaces. Risks/study: otherwise inherits the generic memory model.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/boot_param.h`
Purpose: firmware/boot-parameter ABI for Loongson64 systems. It defines memory-type IDs, firmware structs for memory map, CPU info, UARTs, sensors, IRQ routing, board devices, special attributes, SMBIOS, reset hooks, and global externs like `loongson_memmap`; integration role is parsing firmware-provided platform description into kernel setup. Risks/study: these packed structs are effectively a stable firmware ABI, so field ordering and sizes are critical.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/builtin_dtbs.h`
Purpose: extern declarations for built-in Loongson64 DTBs. The symbols point to linker-emitted blob starts for multiple board/core-count variants, integrating fallback device tree selection with platform boot code. Risks/study: only symbol names are here; selection logic is elsewhere.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/cpu-feature-overrides.h`
Purpose: Loongson64 CPU feature profile. It sets 64-bit/cache/LLSC/WSBH/store-fill related macros and some Loongson-specific properties such as `cpu_has_mac2008_only`, integrating generic MIPS code with Loongson3-era cores. Risks/study: this profile is more specialized than Loongson2EF and intentionally diverges from generic MIPS64 assumptions.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/cpucfg-emul.h`
Purpose: optional CPUCFG emulation layer for older Loongson3 cores. It declares `loongson3_cpucfg_synthesize_data()`, enable/read helpers, and synthesizes `LOONGSON_CFG*` values from `struct cpuinfo_mips`, integrating newer CPUCFG consumers with hardware that lacks native support. Risks/study: only CFG0-3 are meaningfully synthesized; higher selects return `0` by design.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/irq.h`
Purpose: Loongson64 IRQ-space sizing and base definitions. It builds `NR_IRQS` from legacy, CPU, chained, and 256 IO-PIC lines, and sets `MIPS_CPU_IRQ_BASE`/`GSI_MIN_CPU_IRQ`, integrating Loongson interrupt routing with generic IRQ code. Risks/study: comments distinguish “chained” IRQs from direct device IRQs, which matters for controller design.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/kernel-entry-init.h`
Purpose: Loongson64 early assembly hooks for ELPA enablement, store-fill buffer enable, SMP secondary setup, and kexec secondary wait logic via per-core mailbox registers. It depends on PRID decoding and CP0 registers, integrating boot assembly with Loongson3-specific core behavior. Risks/study: PRID-based branching is subtle, especially the different mailbox encoding for Loongson-3B vs 3A generations.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/loongson.h`
Purpose: core platform header for Loongson64, spanning firmware mode, system configuration struct, reboot hooks, DTB/LEFI env init, IRQ dispatch, MMIO/PCI/ICU register maps, per-package config/temp/freq arrays, and many resource constants. It integrates almost every machine-level subsystem on Loongson64. Risks/study: much like the 2EF header, this is dense low-level ABI; global state such as `loongson_sysconf` drives several address constants at runtime.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/loongson_hwmon.h`
Purpose: hardware-monitor and fan-policy ABI for Loongson64. It defines temperature bounds, `get_temp_fun`, `enum fan_control_mode`, `struct temp_range`, and `struct loongson_fan_policy`, integrating thermal sensors with fan control policy logic. Risks/study: `struct loongson_fan_policy` includes a `delayed_work`, so policy objects are active state, not just configuration.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/loongson_regs.h`
Purpose: accessors and bit definitions for Loongson extension registers, CPUCFG, CSR, and time/IPI/mailbox CSRs. It defines `cpu_has_cfg`, `read_cpucfg`, `csr_readl/q`, `csr_writel/q`, many `LOONGSON_CFG*` bitfields, public CSR MMIO aliases, and `drdtime()`, integrating Loongson-specific ISA extensions with kernel feature probing, IPIs, mailbox bootstrapping, and timer access. Risks/study: inline `.word` encodings mean this is tightly bound to assembler and ISA details; incorrect register encoding would fail silently at a very low level.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/mmzone.h`
Purpose: NUMA address decoding for Loongson64. It defines `NODE_ADDRSPACE_SHIFT`, `pa_to_nid`, `nid_to_addrbase`, and `prom_init_numa_memory()`, integrating physical address layout with NUMA memory initialization. Risks/study: the node-ID extraction is hard-coded to high physical address bits.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/pci.h`
Purpose: Loongson64 PCI host constants. It exports `loongson_pci_ops`, `LOONGSON_PCI_IO_START`, and a fixed PCI memory aperture `[0x40000000, 0x7effffff]`, integrating the host bridge with generic PCI code. Risks/study: simpler than the 2EF variant because it does not expose address-window alternatives here.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/spaces.h`
Purpose: Loongson64 address-space overrides. It sets a 64-bit `CAC_BASE`, defines `PCI_PORT_BASE`, `PCI_IOBASE`, `PCI_IOSIZE`, `MAP_BASE`, and `IO_SPACE_LIMIT`, then includes generic spaces. Risks/study: the deliberate 128KB skip for NULL trapping is a notable ABI choice for port-space mapping.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/topology.h`
Purpose: NUMA topology glue for Loongson64. Under `CONFIG_NUMA` it defines `cpu_to_node`, `cpumask_of_node`, `cpumask_of_pcibus`, and `node_distance`, integrating scheduler/topology and PCI affinity with Loongson’s CPU numbering. Risks/study: `cpumask_of_pcibus()` currently returns `cpu_online_mask`, so bus affinity is coarse despite `pcibus_to_node()` being declared.

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/workarounds.h`
Purpose: tiny bitmask catalog of firmware/platform workarounds. `WORKAROUND_CPUFREQ` and `WORKAROUND_CPUHOTPLUG` integrate firmware-provided workaround flags with platform code. Risks/study: only two bits are defined here, so extensibility relies on stable bit allocation.

## `sources/bpf-next/arch/mips/include/asm/mach-malta/cpu-feature-overrides.h`
Purpose: generic Malta board CPU feature hints for MIPS32 and MIPS64 builds. It sets a moderate baseline (TLB, 4kex, counter, LL/SC, CLO/CLZ, etc.) while leaving some properties unspecified for runtime detection, integrating Malta board support with generic MIPS code. Risks/study: many macros are intentionally commented “?” to avoid overcommitting beyond CPU family selection.

## `sources/bpf-next/arch/mips/include/asm/mach-malta/irq.h`
Purpose: Malta IRQ-space size override. It sets `NR_IRQS` to `256` then includes generic IRQ defaults. Risks/study: all detailed board IRQ routing lives elsewhere.

## `sources/bpf-next/arch/mips/include/asm/mach-malta/kernel-entry-init.h`
Purpose: Malta early assembly support for EVA boot. `platform_eva_init`, `kernel_entry_setup`, and `smp_slave_setup` reprogram segment controls when booted in legacy mode and abort via YAMON if required features are missing, integrating the board firmware ABI with an EVA-enabled kernel. Risks/study: this is firmware-aware assembly with hardcoded YAMON entry points and feature tests.

## `sources/bpf-next/arch/mips/include/asm/mach-malta/mach-gt64120.h`
Purpose: Malta GT64120 host bridge base declaration. It exports `_pcictrl_gt64120` and aliases `GT64120_BASE` to that runtime value, integrating the Malta board with GT64120-based PCI code. Risks/study: unlike Cobalt, the base is not a fixed constant.

## `sources/bpf-next/arch/mips/include/asm/mach-malta/mc146818rtc.h`
Purpose: Malta RTC accessor layer for the PIIX4-hosted MC146818-compatible block. `CMOS_READ`/`CMOS_WRITE` use `MALTA_RTC_ADR_REG` and `MALTA_RTC_DAT_REG`, integrating generic RTC code with Malta board register wiring. Risks/study: standard, but board-specific through the MIPS boards headers.

## `sources/bpf-next/arch/mips/include/asm/mach-malta/spaces.h`
Purpose: Malta EVA-specific memory-map override. Under `CONFIG_EVA` it redefines `PAGE_OFFSET`, `PHYS_OFFSET`, `HIGHMEM_START`, and `__pa_symbol` to exploit board aliasing and avoid the I/O hole; otherwise it falls back to generic spaces. Risks/study: this is a subtle virtual/physical remapping contract that directly affects relocatability and memory layout.

## `sources/bpf-next/arch/mips/include/asm/mach-n64/irq.h`
Purpose: Nintendo 64 IRQ-space definition. It sets `NR_IRQS` to `8` and includes generic IRQ defaults. Risks/study: extremely small IRQ namespace reflects the platform’s simple interrupt model.

## `sources/bpf-next/arch/mips/include/asm/mach-n64/kmalloc.h`
Purpose: N64 DMA alignment tuning. It sets `ARCH_DMA_MINALIGN` to `L1_CACHE_BYTES` instead of the generic `128`, integrating allocator behavior with tighter console memory constraints. Risks/study: the comment highlights memory waste as the driver.

## `sources/bpf-next/arch/mips/include/asm/mach-pic32/cpu-feature-overrides.h`
Purpose: PIC32 CPU feature profile. It enables VINT, TLB, LL/SC, and counter support for MIPS32 and explicitly errors out for MIPS64, integrating generic MIPS code with PIC32 constraints. Risks/study: deliberately minimal; 64-bit builds are unsupported by design.

## `sources/bpf-next/arch/mips/include/asm/mach-pic32/irq.h`
Purpose: PIC32 IRQ-space sizing. It sets `NR_IRQS = 256` and `MIPS_CPU_IRQ_BASE = 0`, then includes generic IRQ defaults. Risks/study: simple machine wrapper.

## `sources/bpf-next/arch/mips/include/asm/mach-pic32/spaces.h`
Purpose: PIC32 physical memory offset override for `CONFIG_PIC32MZDA`. It sets `PHYS_OFFSET = 0x08000000` before generic spaces. Risks/study: only one SoC variant is handled here.

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/irq.h`
Purpose: Ralink IRQ-space definition. It sets `GIC_NUM_INTRS = 64`, `NR_IRQS = 256`, then includes generic IRQ defaults. Risks/study: actual SoC-specific numbering lives in companion Ralink headers.

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/mt7620.h`
Purpose: MT7620/MT7628 system-controller register and memory-layout definitions. It provides chip-name constants, revision/system-config field masks, DRAM type/range limits, and helpers `is_mt76x8()` and `mt7620_get_eco()`, integrating SoC identification and memory probing with platform code. Risks/study: several fields differ on MT7628 versus MT7620, so callers must branch correctly.

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/mt7620/cpu-feature-overrides.h`
Purpose: MT7620 CPU feature profile. It sets MIPS32r2, DSP, watch, LL/SC, and 32-byte line-size assumptions for this embedded core. Risks/study: broadly similar to other Ralink embedded profiles, but with DSP enabled.

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/mt7621.h`
Purpose: MT7621 system-controller and memory-layout definitions. It declares PALMBUS/system-controller base addresses, chip-name/revision fields, and lowmem/highmem apertures, integrating SoC discovery and RAM layout with the platform code. Risks/study: this header is strictly descriptive; no helper functions are provided here.

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/mt7621/cpu-feature-overrides.h`
Purpose: MT7621 CPU feature profile. It enables MIPS32r2, DSP, MT, userlocal, and disables dcache aliases/vtag icache/rixi/tlbinv, integrating kernel code with the dual-core MT7621 CPU behavior. Risks/study: compared with MT7620, this header adds `cpu_has_mipsmt` and `cpu_has_userlocal`.

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/ralink_regs.h`
Purpose: common Ralink SoC-type enum and system/memory-controller raw accessors. It exports `ralink_soc`, global membase pointers, and `rt_sysc_*`/`rt_memc_*` helpers, integrating SoC detection and MMIO access across RT/MT families. Risks/study: `rt_sysc_m32()` performs read-modify-write without locking, so concurrency expectations belong to callers.

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/rt288x.h`
Purpose: RT2880 system-controller definitions. It exposes chip-name/ID/system-config offsets, ID/revision masks, and SDRAM size bounds, integrating early SoC identification and memory sizing for this older Ralink family. Risks/study: simpler than later MT76xx headers and assumes a single SDRAM base.

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/rt288x/cpu-feature-overrides.h`
Purpose: RT288x CPU feature profile. It sets MIPS32r2-style embedded-core capabilities with 16-byte caches and no DSP/MT. Risks/study: the smaller cacheline size is the main divergence from later Ralink SoCs.
