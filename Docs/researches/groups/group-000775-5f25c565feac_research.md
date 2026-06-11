## `sources/bpf-next/arch/mips/include/asm/mach-ralink/rt305x.h`
Purpose: RT305x-family SoC ID and register-map header for early platform code. Key symbols are `ralink_soc`, the `soc_is_*()` inline probes, `RT305X_SYSC_BASE`, chip-name constants, SYSCFG/CHIP_ID bitfields, GPIO mux pin numbers, and memory-size bounds; it depends on `enum ralink_soc_type`, `KSEG1ADDR`, `BIT`, and `__iomem` from surrounding MIPS/Linux headers. Integration role is as the canonical description of RT3050/3052/3350/3352/5350 detection and sysc/MMIO layout; risks are heavy macro use, raw physical constants, and variant-specific fields mixed in one file, so study it alongside the SoC detection path and sysc register consumers.

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/rt305x/cpu-feature-overrides.h`
Purpose: hard-wires CPU capability macros for RT305x kernels so generic MIPS code compiles for the expected core. Important configuration is the fixed feature matrix (`cpu_has_tlb`, `cpu_has_mips32r2`, `cpu_has_dsp`, no FPU/64-bit) plus 32-byte I/D cache line helpers; it has no local dependencies beyond the generic feature override inclusion model. Integration is compile-time specialization of low-level MM, exception, cache, and atomic code; risk is that any mismatch with real silicon or later variants becomes a silent build-time assumption.

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/rt3883.h`
Purpose: RT3662/RT3883 SoC register and bitfield map. It defines the MMIO base/size layout for major peripherals, sysc/reset/interrupt bits, GPIO numbering, flash width encoding, and memory-size limits; dependencies are `BIT`, `KSEG1ADDR`, `__iomem`, and generic MIPS address-space support. Integration role is board support, reset/clock bring-up, and device-driver register targeting; visible risks are duplicated `RT3883_SDRAM_BASE`, dense magic constants, and shared use across multiple variants where wrong register selection would be hard to detect.

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/rt3883/cpu-feature-overrides.h`
Purpose: compile-time CPU capability profile for RT3883-class systems. It mirrors the RT305x override pattern with MIPS32r1/r2, DSP, LL/SC, no FPU, no 64-bit, and 32-byte cache lines; dependencies are only the generic MIPS feature-override mechanism. Integration is the same low-level arch specialization path, and the main risk is silent architectural drift if reused for slightly different cores.

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/spaces.h`
Purpose: machine-specific IO-space definitions for Ralink MIPS platforms. Important symbols are `PCI_IOBASE`, `PCI_IOSIZE`, `IO_SPACE_LIMIT`, and the conditional `pci_remap_iospace` alias before including `asm/mach-generic/spaces.h`; it depends on `mips_io_port_base`, `SZ_64K`, and the generic space header. Integration is PCI/port-IO setup for platform code; risk is that the fixed 64K IO window is a hard ABI assumption for downstream PCI code.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/cpu-feature-overrides.h`
Purpose: fixed CPU feature description for the RC32434’s built-in MIPS 4Kc core. Important configuration is the explicit enable/disable matrix, notably MIPS32r1 only, no MT/DSP/FPU, 16-byte cache lines, and `cpu_has_mcheck`; it relies on generic inclusion conventions only. Integration is compile-time shaping of core MIPS behavior, and study should focus on places where 16-byte cache-line assumptions affect DMA or cache maintenance.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/ddr.h`
Purpose: RC32434 DDR controller register layout and bitfield catalog. Key items are `struct ddr_ram`, `DDR0_PHYS_ADDR`, bank base masks, and detailed field masks/shifts for timing/type/custom control registers; it depends on `u32` and `BIT_TO_MASK()` via `rb.h`. Integration is low-level memory-controller init and tuning; risk is that the header is purely descriptive, so any caller must apply masks/shifts correctly and preserve reserved bits.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/dma.h`
Purpose: DMA engine descriptor and channel register definition for RC32434. Important symbols are `struct dma_desc`, `struct dma_reg`, `struct dma_channel`, descriptor control/status bits, channel-mode values, and the channel index assignments for Ethernet/FIFO/PCI paths; it depends on `rb.h` for basic types. Integration is the ABI between DMA-capable drivers and the on-chip engine; risks are physical-address assumptions in descriptors and raw bitfield composition without helper setters.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/dma_v.h`
Purpose: small inline helper layer for the RC32434 DMA engine. It adds `IS_DMA_USED`, `DMA_COUNT`, a halt timeout constant, and three inline routines to halt/start/chain DMA using `__raw_readl/__raw_writel`; dependencies are `dma.h`, `rc32434.h`, and MMIO primitives. Integration is driver-side control flow for descriptor execution; risks are polling without delay/backoff, a boolean-style `rc32434_halt_dma()` return that encodes timeout as `1`, and no memory barriers around descriptor ownership.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/eth.h`
Purpose: register map and descriptor-status definitions for the RC32434 Ethernet MAC. Important content includes `struct eth_regs`, MAC/MII/register bit masks, and Rx/Tx `devcs` flag definitions used with DMA descriptors; it is largely standalone beyond `u32`. Integration is MAC driver bring-up, PHY access, address filtering, and DMA status decoding; visible risks are naming inconsistencies in the `ETH_CFSA*` macros and a very register-layout-dependent struct that must match hardware exactly.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/gpio.h`
Purpose: GPIO register layout and alternate-function definitions for the RB532/RC32434 platform. Key items are `struct rb532_gpio_reg`, bit definitions for UART/M&P/PCI/NAND-related pins, board-level GPIO numbers, and extern setters for interrupt level/status/function; dependencies are core integer types and external implementations of the `rb532_gpio_*` functions. Integration role is pinmux/GPIO control and board-specific interrupt handling; risk is mixed abstraction levels where raw SoC bits and board semantic names share one namespace.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/integ.h`
Purpose: integrated error/watchdog register description. It defines `struct integ`, the base address, named error-counter indexes, and watchdog control bit numbers; it depends on `rb.h` for types. Integration is watchdog and error-status handling in platform code; risk is that `RC32434_WTC_*` are bit numbers rather than ready-made masks, so misuse is easy.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/irq.h`
Purpose: RC32434 interrupt-numbering and group-layout header. Important symbols are `NR_IRQS`, interrupt-controller base formulas, group bases, and named IRQs for UART/Ethernet/GPIO mapping; it depends on `asm/mach-generic/irq.h` and `rb.h` for `REGBASE`. Integration is the bridge between hardware interrupt groups and Linux virq numbering; study note: the comments around group numbering are terse, so tracing actual group-to-source wiring is necessary before changing mappings.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/pci.h`
Purpose: large RC32434 PCI host/target controller register, bitfield, DMA, and built-in device configuration header. It defines `struct pci_reg`, `struct pci_msu`, config-space field encodings, local base window controls, DMA transaction types, and a full set of `KORINA_*` constants for initializing the integrated controller; dependencies are basic integer types and endianness via `__MIPSEB__`. Integration is host-bridge setup, config-space access, inbound/outbound window programming, and PCI DMA descriptor semantics; visible risks include dense magic constants, endian-conditional macros, and an apparent typo `#define PCI_CTL PCIM_PRIO 4` that looks malformed and worth verifying before reuse.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/prom.h`
Purpose: board PROM parsing constants for RC32434/RB532-class systems. Important symbols are `PROM_ENTRY(x)`, SR/NMI and serial-speed markers, boot argument tags (`FREQ_TAG`, `KMAC_TAG`, `MEM_TAG`, `BOARD_TAG`), and board ID strings; there are no complex dependencies. Integration is early boot firmware handoff and command-line/environment parsing; risk is hard-coded ROM layout and string tags acting as an ABI with firmware.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/rb.h`
Purpose: central board/SoC utility header for RC32434. It supplies `REGBASE`, latch/control register offsets, `BIT_TO_MASK`, small device structs (`dev_reg`, `korina_device`, `mpmc_device`), and extern latch helpers; dependencies include `KSEG1ADDR`, `struct net_device`, `spinlock_t`, and `__iomem` from wider kernel headers. Integration is shared platform glue across GPIO, DDR, timer, PCI, and Ethernet code; risk is wide coupling through this header and board-specific naming (`korina`) leaking into generic-looking helpers.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/rc32434.h`
Purpose: tiny RC32434 CPU utility header. It defines `IDT_CLOCK_MULT` and `rc32434_sync()` issuing a `sync` instruction, and depends on `linux/delay.h`/`linux/io.h` for surrounding low-level support. Integration is minimal but central for code that needs a pipeline/barrier primitive; study note: this is not a full memory-barrier API, just a raw CPU sync.

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/timer.h`
Purpose: timer/RTC register description for RC32434. Important symbols are `struct timer_counter`, `struct timer`, base/count constants, watchdog-like `CTC` bit positions, and RTC/count/compare masks using `BIT_TO_MASK`; it depends on `rb.h`. Integration is platform timer-clockevent/clocksource support; risk is again bit-number versus bit-mask ambiguity in some names (`*_BIT` vs `*_MSK`).

## `sources/bpf-next/arch/mips/include/asm/mach-rm/cpu-feature-overrides.h`
Purpose: fixed feature profile for RM200-era systems, apparently targeting R4600/R5000-class CPUs. Key configuration enables 64-bit support and LL/SC but disables watch, EJTAG, MIPS16, DSP, and MIPS32/64 ISA revision flags; it also derives `cpu_has_dc_aliases` from `PAGE_SIZE`. Integration is compile-time specialization for this machine family; study note: the mix of 64-bit core traits with zeroed MIPS64 revision flags is intentional-looking legacy compatibility and should be read carefully.

## `sources/bpf-next/arch/mips/include/asm/mach-sibyte/cpu-feature-overrides.h`
Purpose: fixed capability matrix for SiByte MIPS64 processors. Important symbols describe 64-bit, MIPS32r1/MIPS64r1, coherent icache traits, 32-byte cache lines, and absence of DSP/MT/userlocal; dependencies are generic feature-override conventions. Integration is low-level arch tuning for SiByte builds; risk is platform-wide assumptions around cache behavior and no runtime probing.

## `sources/bpf-next/arch/mips/include/asm/mach-tx49xx/cpu-feature-overrides.h`
Purpose: minimal override set for TX49xx processors. It mainly asserts LL/SC and 64-bit support, disables several optional ISA features, and leaves cache-line sizing elsewhere; there are no local dependencies. Integration is a sparse patch over generic CPU handling, so study should compare what is intentionally omitted versus inherited from common MIPS logic.

## `sources/bpf-next/arch/mips/include/asm/mach-tx49xx/ioremap.h`
Purpose: platform-specific direct-map optimization for TX49xx `ioremap`. `plat_ioremap()` returns a direct KSEG-style mapping for a 4MB window above `TXX9_DIRECTMAP_BASE`, and `plat_iounmap()` treats such addresses as unmap-free; it depends on `phys_addr_t` and generic ioremap hooks. Integration is MMIO mapping fast-path support; risk is tight dependence on address ranges and cast truncation patterns such as `(unsigned long)(int)offset`.

## `sources/bpf-next/arch/mips/include/asm/mach-tx49xx/kmalloc.h`
Purpose: architecture DMA-alignment override. It simply sets `ARCH_DMA_MINALIGN` to `L1_CACHE_BYTES`, depending on that cache-line definition from the wider arch headers. Integration is slab/kmalloc alignment for DMA-safe buffers; risk is small but important, since changing cache-line assumptions changes allocator ABI.

## `sources/bpf-next/arch/mips/include/asm/mach-tx49xx/mangle-port.h`
Purpose: port-IO address/data swizzling policy for TX49xx. It leaves byte access unchanged, converts word/long/quad values with `le*_to_cpu` for port IO, and keeps memory-space variants mostly identity; dependencies are endian conversion types/macros from the wider kernel. Integration is the low-level backend for in/out helpers; study note: the split between `ioswab*` and `__mem_ioswab*` is the important semantic distinction here.

## `sources/bpf-next/arch/mips/include/asm/mach-tx49xx/spaces.h`
Purpose: TX49xx virtual-space customization. It only overrides `FIXADDR_TOP` before including `asm/mach-generic/spaces.h`, so its integration role is to place fixmap space correctly for this machine family. Risk is entirely architectural: any mismatch with the platform’s virtual map would break early MM code.

## `sources/bpf-next/arch/mips/include/asm/machine.h`
Purpose: generic MIPS machine-description/FDT matching API. Important symbols are `struct mips_machine`, linker-section helpers `MIPS_MACHINE` and `for_each_mips_machine`, `mips_machine_is_compatible()`, `struct mips_fdt_fixup`, and `apply_mips_fdt_fixups()`; dependencies are libfdt and OF headers. Integration is early platform selection and DT fixup orchestration; risk is that correctness depends on linker section ordering and valid root-node compatibility strings.

## `sources/bpf-next/arch/mips/include/asm/mc146818-time.h`
Purpose: MIPS wrapper for reading CMOS/RTC time via the MC146818 library. Under `CONFIG_RTC_MC146818_LIB` it defines `mc146818_get_cmos_time()` using `mc146818_get_time()`, `rtc_tm_to_time64()`, and `pr_err`; dependencies are Linux RTC/time headers. Integration is platform-independent RTC boot-time reading; risk is fallback behavior returning `0` on failure, which aliases the Unix epoch.

## `sources/bpf-next/arch/mips/include/asm/mc146818rtc.h`
Purpose: compatibility shim that re-exports the generic `mc146818rtc.h`. It has no logic beyond the include guard and the include itself. Integration is source compatibility for MIPS code expecting an asm-local RTC header; no substantive risk beyond include-path indirection.

## `sources/bpf-next/arch/mips/include/asm/mips-boards/bonito64.h`
Purpose: exhaustive Bonito64 system-controller register map and bitfield header. It exposes address windows, PCI config registers, GPIO/ICU/PCI-cache/DMA registers, and many encoding helpers around the `BONITO()` raw volatile accessor; dependencies include `_pcictrl_bonito`, `_pcictrl_bonito_pcicfg`, and basic integer types. Integration is board-controller bring-up and PCI/interrupt/memory-window programming; risks are extensive raw MMIO macro access, endian-sensitive semantics, and high bug surface from manual bitfield composition.

## `sources/bpf-next/arch/mips/include/asm/mips-boards/generic.h`
Purpose: generic MIPS board-support constants layered on top of Bonito definitions. Important items are ASCII display addresses, `MIPS_REVISION_*` IDs, the `MIPS_REVISION_CORID`/`SCONID` macros that `ioremap()` the revision register, and the conditional `mips_pcibios_init()` declaration; dependencies are addrspace/byteorder headers and `bonito64.h`. Integration is board identification and common early setup; visible risk is repeated `ioremap()` inside macros if callers evaluate them often.

## `sources/bpf-next/arch/mips/include/asm/mips-boards/launch.h`
Purpose: CPU secondary-launch mailbox format for MIPS boards. It defines `struct cpulaunch`, assembler offsets, flag bits (`LAUNCH_FREADY/FGO/FGONE`), mailbox base/count, and the polling period constant; there are no heavy dependencies. Integration is SMP bring-up protocol between boot CPU and secondaries; study note: the struct padding comment shows cache-line placement is part of the ABI.

## `sources/bpf-next/arch/mips/include/asm/mips-boards/malta.h`
Purpose: Malta board address map and controller helper header. Key symbols include GT/Bonito/MSC port-base helpers, GIC/GCMP/CPC/MSC register bases, RTC/SMSC Super I/O register numbers, `MALTA_JMPRS_REG`, and `malta_dt_shim()`; dependencies are `ioremap`, GT/MSC accessors, and other board headers. Integration is Malta early boot, port-IO setup, DT shim selection, and peripheral configuration; risk is heavy dependence on runtime `ioremap()` in inline helpers plus multiple possible system-controller backends.

## `sources/bpf-next/arch/mips/include/asm/mips-boards/maltaint.h`
Purpose: interrupt numbering layout for Malta across classic and EIC styles. It defines ISA base IRQs, CPU interrupt offsets, and Soc-it Classic/EIC base ranges and offsets; dependencies are minimal. Integration is mapping board/platform interrupt sources into Linux IRQ numbers; study note: the same logical sources have different numbers in classic versus EIC mode, so consumers must use the right namespace.

## `sources/bpf-next/arch/mips/include/asm/mips-boards/msc01_pci.h`
Purpose: register map and field definitions for the MIPS System Controller PCI block. It defines register offsets, bit encodings, absolute-address macros based on `_pcictrl_msc`, and simple `MSC_READ/MSC_WRITE` accessors; dependencies are raw MMIO, integer types, and the board code supplying `_pcictrl_msc`. Integration is Malta/SOC-it PCI host configuration and config-space access; visible risk is copy-paste error potential, especially `MSC01_PCI_HEAD12` through `HEAD15` all mapping to `HEAD11_OFS` in this snippet.

## `sources/bpf-next/arch/mips/include/asm/mips-boards/piix4.h`
Purpose: Intel PIIX4 southbridge config-space and PM register constants for MIPS boards. Important configuration covers PIRQ routing, SERIRQ, top-of-memory, IDE decode enable bits, PM base/misc bits, PM I/O suspend control, and the `PIIX4_SUSPEND_MAGIC` value; it has no complex dependencies. Integration is southbridge setup and power-management control from board code; risk is straightforward register-ABI fragility if the wrong PCI function or offset is used.

## `sources/bpf-next/arch/mips/include/asm/mips-boards/sead3-addr.h`
Purpose: SEAD3 board physical address map. It enumerates target decode regions, GIC/shared/local sections, USB, SRAM/FPGA/flash ranges, and a handful of PIC32/CPLD register bits such as `SEAD3_PI_PIC32_USB_STATUS_*`; dependencies are none beyond basic constants. Integration is board bring-up and fixed MMIO targeting; risk is that it is pure address catalog data with no type safety.

## `sources/bpf-next/arch/mips/include/asm/mips-boards/sim.h`
Purpose: simulator control pseudo-API. It defines numeric control codes (`STATS_*`, `TRACE_*`) and a `simcfg(code)` macro emitting a special `sltiu` instruction sequence; dependencies are only inline asm support. Integration is simulator-only instrumentation hooks; risk is that the semantics are entirely external to the kernel source and effectively opaque without simulator documentation.

## `sources/bpf-next/arch/mips/include/asm/mips-cm.h`
Purpose: Coherence Manager (CM) register API, accessors, bitfields, and helper logic. Important pieces are the external CM base pointers/state, GCR accessor-generation macros, many GCR/Cx register definitions, helpers such as `mips_cm_present()`, `mips_cm_l2sync()`, `mips_cm_revision()`, `mips_cm_max_vp_width()`, and redirect-region locking APIs; dependencies are `mips-cps.h` inclusion, `CPS_ACCESSOR_*`, bitfield helpers, CPU topology helpers, and raw IO. Integration is central to multi-core/cluster coherence, error reporting, L2 sync, GIC/CPC discovery, and other-core register access; risks are global shared-state access, conditional behavior on CM revision width, and the need to respect lock/unlock protocols around redirect registers.

## `sources/bpf-next/arch/mips/include/asm/mips-cpc.h`
Purpose: Cluster Power Controller register API layered on the CPS accessor framework. It defines CPC base discovery/probing helpers, register offsets and bitfields for power-up, sequencing, per-core commands/state, and other-core locking hooks; dependencies are `mips-cps.h`, `CPS_ACCESSOR_*`, and CM redirect infrastructure. Integration is cluster/core power sequencing and VP stop/start control; risk is that correct use depends on CM/CPC lock ordering and on hardware-specific sequencing delays not expressed in this header.

## `sources/bpf-next/arch/mips/include/asm/mips-cps.h`
Purpose: common CPS framework glue for CM/CPC/GIC. It provides the generic accessor-generation macros for 32/64-bit MMIO, includes the CM/CPC/GIC APIs, and exposes topology helpers such as `mips_cps_numclusters()`, `mips_cps_numcores()`, `mips_cps_numiocu()`, `mips_cps_numvps()`, and `mips_cps_multicluster_cpus()`; dependencies are CPU topology data, `mips_cm_is64`, raw IO, and Linux bitfield/cpumask support. Integration is the core abstraction layer for coherent multi-cluster MIPS systems; study note: the 64-bit accessor fallbacks and redirect-based cross-cluster reads are the key mechanisms to understand.

## `sources/bpf-next/arch/mips/include/asm/mips-gic.h`
Purpose: Global Interrupt Controller register API atop the CPS accessor model. It defines shared/local/redirect/user offsets, a large set of accessor macros for whole registers, per-interrupt registers, and bit-per-interrupt state, plus GIC config/route/compare/local-interrupt definitions and helper APIs like `mips_gic_present()` and `mips_gic_vx_map_reg()`; dependencies are `mips-cps.h`, raw IO, and `mips_cm_is64`. Integration is interrupt routing, masking, polarity/trigger programming, and timer/perf/FDC interrupt lookup on GIC systems; visible risk is macro complexity, and the `GIC_VX_ACCESSOR_*_INTR_BIT` definitions appear arity-inconsistent with `GIC_ACCESSOR_*_INTR_BIT`, which is worth verifying before use.

## `sources/bpf-next/arch/mips/include/asm/mips-r2-to-r6-emul.h`
Purpose: interface and stats definitions for the MIPS R2-on-R6 instruction emulator. Important symbols are the per-CPU/debugfs stats structs, `MIPS_R2_STATS`/`MIPS_R2BR_STATS` macros, decoder table struct, `do_trap_or_bp()` declaration, the `mipsr2_emulation` toggle, `mipsr2_decoder()`, and `NO_R6EMU`; dependencies include `struct pt_regs`, `__get_user`, preemption control, and debugfs config. Integration is exception-path instruction emulation on R6 cores; risks are trap-path cost, conditional stats side effects, and the stubbed-out no-op decoder when the emulator is disabled.

## `sources/bpf-next/arch/mips/include/asm/mips_mt.h`
Purpose: small common declaration header for MIPS MT support. It exposes `tclimit`, `vpelimit`, the MT FPU cpumask/threshold globals, optional `mips_mt_set_cpuoptions()`, and `mt_class`; dependencies are `cpumask.h` and `struct class`. Integration is policy/configuration sharing across MT-capable kernel models; it is intentionally declarative, so study must continue in the implementation files.

## `sources/bpf-next/arch/mips/include/asm/mipsmtregs.h`
Purpose: comprehensive CP0/GPR accessor and bitfield header for MIPS MT/VPE/TC registers. Important content includes C and assembly register access macros, field encodings for MVP/VPE/TC registers, helpers like `core_nvpes()`, `dvpe()/evpe()`, `dmt()/emt()`, `ehb()`, `mftc0/mttc0`, `mftgpr/mttgpr`, and convenience accessors for targeted VPE/TC state; dependencies are `asm/mipsregs.h`, ISA-specific assembler macro support, and `instruction_hazard()`. Integration is the low-level control surface for enabling/disabling VPEs/threads and manipulating other-thread state; risk is very high sensitivity to ISA level, assembler support, and ordering/barrier correctness.

## `sources/bpf-next/arch/mips/include/asm/mipsprom.h`
Purpose: legacy PROM call number definitions plus `prom_getenv()` declaration. It enumerates dozens of firmware service IDs (`PROM_RESET`, `PROM_EXEC`, I/O, cache, env, parser, NV storage, etc.) that form a numeric ABI with monitor firmware; dependencies are minimal. Integration is old-style PROM interaction code during early boot or firmware handoff; risk is that many entries are marked `XXX`, so semantics are intentionally underdocumented in this header.
