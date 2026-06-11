## `sources/bpf-next/arch/m68k/include/asm/floppy.h`
Purpose: m68k glue for the generic floppy driver, mainly Q40 and Sun3x, including pseudo-DMA setup and the interrupt entrypoint `floppy_hardint()`. Important symbols are platform-selected I/O helpers (`fd_inb`, `fd_outb`), IRQ/DMA shims (`fd_request_irq`, `fd_request_dma`, `fd_dma_setup`), `m68k_floppy_init()`, and the virtual-DMA globals (`virtual_dma_*`, `doing_pdma`). Dependencies include `<asm/io.h>`, `<linux/vmalloc.h>`, `<asm/sun3xflop.h>`, `dma_spin_lock`, platform macros like `MACH_IS_Q40`, and generic floppy symbols such as `floppy_interrupt`, `FD_STATUS`, `FD_DATA`, `STATUS_DMA`, and `use_virtual_dma`. Integration role is as an arch header consumed by common floppy code via expected macro names; risks/study notes: heavy global mutable state, config/platform branching in inline code, and tight coupling to register semantics make IRQ/PDMA bugs likely and hard to test.

## `sources/bpf-next/arch/m68k/include/asm/fpu.h`
Purpose: defines `FPSTATESIZE`, the maximum saved FPU state size, entirely from Kconfig-selected CPU/FPU variants. The main configuration points are `CONFIG_M68020/030/040/060`, `CONFIG_M68KFPU_EMU`, and `CONFIG_COLDFIRE && CONFIG_MMU`, with fallback `0` when no FPU state exists. Integration role is ABI-facing sizing for task/thread state and save/restore code. Risk/study note: this constant must stay synchronized with real save-frame layouts and with structures referenced by the emulator/switch code.

## `sources/bpf-next/arch/m68k/include/asm/ftrace.h`
Purpose: placeholder header with no m68k-specific ftrace definitions. Integration role is simply to satisfy generic include paths. Risk/study note: absence of content implies either no arch override is needed or tracing support is minimal here.

## `sources/bpf-next/arch/m68k/include/asm/hash.h`
Purpose: provides an m68k-specific `__hash_32()` for `CONFIG_M68000`, avoiding unavailable `MULU.L` and expressing the multiply-by-golden-ratio hash via hand-written inline asm. Important symbols are `HAVE_ARCH__HASH_32`, the asm addition chain, and the final `((u16)(x*0x61c8) << 16) + a + b` composition. Dependencies are the compiler’s inline-asm constraints and generic hash users expecting `__attribute_const__` semantics. Risks/study notes: this is performance- and codegen-sensitive, comments document GCC mis-optimizations, and any asm constraint change can silently break correctness or cycle count.

## `sources/bpf-next/arch/m68k/include/asm/hp300hw.h`
Purpose: small HP300 hardware declaration header. Important symbol is the external `unsigned long hp300_model`, with `bootinfo-hp300.h` supplying related platform IDs/types. Integration role is to expose a machine-model global to HP300-specific code. Risk/study note: pure declaration header, so meaning comes from the producer of `hp300_model`.

## `sources/bpf-next/arch/m68k/include/asm/hwtest.h`
Purpose: declares tiny helpers for probing whether hardware registers exist and are writable. Important symbols are `hwreg_present()` and `hwreg_write()`, both using volatile register pointers. Integration role is safe-ish feature detection for optional hardware without crashing the platform code. Risk/study note: probe semantics are architecture- and bus-fault-sensitive, and the implementation lives elsewhere.

## `sources/bpf-next/arch/m68k/include/asm/idprom.h`
Purpose: defines the Sun-style IDPROM layout and init entrypoints. Important symbols are `struct idprom`, global pointer `idprom`, `idprom_init()`, and `SUN3_IDPROM_BASE`. Dependencies are `<linux/types.h>` and consumers that parse machine type, MAC address, serial, and checksum from this packed layout. Risks/study notes: the 24-bit bitfield `id_sernum:24` is ABI/layout-sensitive, especially across compiler/endianness assumptions.

## `sources/bpf-next/arch/m68k/include/asm/intersil.h`
Purpose: register and bit definitions for the Intersil 7170 RTC used on Sun3 systems. Important symbols are the command bit masks, `struct intersil_dt`, `struct intersil_7170`, `clock_va`, `intersil_clock`, and `intersil_clear()`. Integration role is low-level RTC access via a memory-mapped global base. Risk/study note: struct layout must match hardware byte layout exactly; no barriers or access wrappers beyond volatile casting are provided.

## `sources/bpf-next/arch/m68k/include/asm/io.h`
Purpose: top-level m68k I/O selection header, choosing `io_no.h` for uClinux/ColdFire and `io_mm.h` otherwise. Important symbols are the inclusion switch and the big-endian aliases `gf_ioread32`/`gf_iowrite32`. Integration role is the arch entrypoint before `asm-generic/io.h`. Risk/study note: the entire I/O model changes across MMU/ColdFire builds, so callers rely heavily on the right config path.

## `sources/bpf-next/arch/m68k/include/asm/io_mm.h`
Purpose: MMU/ISA-oriented I/O mapping layer for m68k, with per-platform ISA bridge translation for Q40, Amiga PCMCIA, and Atari ROM ISA. Important symbols include bridge base macros, `ISA_TYPE`/`ISA_SEX`, translation helpers `isa_itb/itw/itl` and `isa_mtb/mtw`, the full `isa_in*/out*` family, ROM-ISA variants, and the final remapping of generic names like `inb`, `readb`, `writel`. Dependencies are `raw_io.h`, `virtconvert.h`, `kmap.h`, and many `CONFIG_*` platform knobs. Risks/study notes: heavy macro indirection, endian-sensitive paths, and dual-definition logic for ROM ISA vs regular ISA make this header a major integration hotspot.

## `sources/bpf-next/arch/m68k/include/asm/io_no.h`
Purpose: non-MMU / ColdFire I/O access layer using mostly direct volatile dereferences, with optional special handling for internal-vs-bus I/O ranges. Important symbols are `iomem()`, `__raw_read*`/`__raw_write*`, `cf_internalio()`, and the config-driven PCI window constants (`PCI_MEM_*`, `PCI_IO_*`). Integration role is the low-level implementation behind generic `readb/readw/readl` and friends when no MMU-style remap layer exists. Risks/study notes: behavior flips on `IOMEMBASE` and `CONFIG_COLDFIRE`; endian swapping for bus ranges is easy to misuse and correctness depends on accurate address classification.

## `sources/bpf-next/arch/m68k/include/asm/irq.h`
Purpose: core m68k IRQ numbering and interrupt-controller declarations. Important symbols are config-dependent `NR_IRQS`, auto-vector constants `IRQ_AUTO_1..7`, `IRQ_USER`, `do_IRQ`, `irq_err_count`, and setup hooks like `m68k_setup_auto_interrupt()` and `m68k_setup_irq_controller()`. Integration role is the arch IRQ contract consumed by platform interrupt code and generic IRQ core. Risks/study notes: `NR_IRQS` varies widely by platform, so mismatched config assumptions can corrupt IRQ tables or routing.

## `sources/bpf-next/arch/m68k/include/asm/irqflags.h`
Purpose: inline interrupt flag save/disable/enable/restore primitives using status-register manipulation. Important symbols are `arch_local_save_flags`, `arch_local_irq_disable`, `arch_local_irq_enable`, `arch_local_irq_restore`, and `arch_irqs_disabled_flags`; ColdFire and MMU/Q40 cases have distinct asm paths. Dependencies are `<asm/thread_info.h>`, `<asm/entry.h>`, `ALLOWINT`, `hardirq_count()`, and machine macros like `MACH_IS_ATARI`. Risks/study notes: this is correctness-critical low-level code; Atari special-casing and conditional enable logic mean subtle regressions can affect nesting or mask semantics.

## `sources/bpf-next/arch/m68k/include/asm/kexec.h`
Purpose: m68k kexec/crash header defining broad address limits and arch ID when `CONFIG_KEXEC_CORE` is enabled. Important symbols are the `KEXEC_*_MEMORY_LIMIT` macros, `KEXEC_CONTROL_PAGE_SIZE`, `KEXEC_ARCH`, and stub `crash_setup_regs()`. Integration role is satisfying generic kexec interfaces for the architecture. Risk/study note: `crash_setup_regs()` is explicitly a dummy, so crash dump register capture may be incomplete.

## `sources/bpf-next/arch/m68k/include/asm/kmap.h`
Purpose: declares MMU-side ioremap/iounmap and simple `memset_io`/`memcpy_*io` helpers, plus trivial `ioport_map()` for all builds. Important symbols are `__ioremap()`, `ioremap()`, `ioremap_wt()`, `iounmap()`, and the builtins-based memory helpers. Integration role is the bridge between physical device addresses and `__iomem` pointers. Risks/study notes: on m68k `ioport_map()` is just a cast, so port-vs-memory separation is largely conventional.

## `sources/bpf-next/arch/m68k/include/asm/libgcc.h`
Purpose: provides an optimized `umul_ppmm` macro for 64-bit multiply helpers on CPUs with hardware support. Important symbols are the `CONFIG_CPU_HAS_NO_MULDIV64` guard and the `mulu.l` inline asm sequence producing high/low halves. Integration role is arch acceleration for libgcc-style helper code such as `muldi3`. Risk/study note: asm constraints and CPU capability config must match reality or math helper correctness breaks.

## `sources/bpf-next/arch/m68k/include/asm/linkage.h`
Purpose: m68k linkage/alignment definitions and `asmlinkage_protect*` macros to stop GCC from reusing caller-owned stack argument slots. Important symbols are `__ALIGN`, `__ALIGN_STR`, and the `__asmlinkage_protect0..6` family. Integration role is ABI hygiene for low-level entry/exit code and syscall-like functions. Risk/study note: compiler-behavior assumptions are explicit here; changing calling convention details can invalidate the trick.

## `sources/bpf-next/arch/m68k/include/asm/m5206sim.h`
Purpose: register map and IRQ/GPIO constants for the ColdFire 5206/5206e System Integration Module. Important symbols include `CPU_NAME`, `MCF_BUSCLK`, the many `MCFSIM_*` offsets, peripheral bases (`MCFTIMER_BASE*`, `MCFUART_BASE*`, `MCFI2C_BASE0`), and IRQ IDs like `MCF_IRQ_UART0`. Dependencies include `m52xxacr.h`, `MCF_MBAR`, `MCF_CLK`, and several board config options (`CONFIG_M5206e`, `CONFIG_NETtel`). Integration role is a board/SoC descriptor header consumed by drivers and early init. Risks/study notes: address constants and IRQ numbers are variant-specific; even UART base ordering changes under `CONFIG_NETtel`.

## `sources/bpf-next/arch/m68k/include/asm/m520xsim.h`
Purpose: register definitions for ColdFire 5207/5208 SIM, especially interrupt controller, SDRAM, GPIO, PIT, UART, FEC, QSPI, reset, power, and I2C blocks. Important symbols are `MCFICM_INTC0`, `MCFINTC0_SIMR/CIMR/ICR0`, `MCFINT_*` and `MCF_IRQ_*` constants, plus broad peripheral base addresses. Integration role is SoC-wide MMIO/IRQ metadata for low-level drivers. Risk/study note: this header mixes raw absolute addresses with derived vector math; consumers must distinguish interrupt source number from Linux IRQ number.

## `sources/bpf-next/arch/m68k/include/asm/m523xsim.h`
Purpose: ColdFire 523x SIM register/IRQ/GPIO/peripheral definitions. Important symbols are dual interrupt controller bases `MCFICM_INTC0/1`, `MCFINT_*` source numbers, `MCF_IRQ_*` vectors, SDRAM, reset, UART/FEC/QSPI/DMA/PIT/EPORT/GPIO bases, and pin-assignment registers. Integration role is the hardware namespace for 523x platform support. Risk/study note: the generic GPIO aliases hide a large banked GPIO layout, so pin mapping studies need the specific bank symbols, not just `MCFGPIO_PODR`.

## `sources/bpf-next/arch/m68k/include/asm/m525xsim.h`
Purpose: SIM definitions for ColdFire 5249/5251/5253-family parts, including primary and secondary MBAR regions. Important symbols are `MCF_MBAR2`, the main `MCFSIM_*` blocks, secondary interrupt controller priority/vector registers, peripheral bases, `MCFINTC2_VECBASE`, GPIO interrupt IRQs, and the `m5249c3_setup` assembler macro for board bring-up. Integration role is both register catalog and early-boot board setup support. Risks/study notes: this file is unusually board-aware; the assembly macro hardcodes PLL and chip-select setup, so reuse outside that board family is risky.

## `sources/bpf-next/arch/m68k/include/asm/m5272sim.h`
Purpose: register, IRQ, and peripheral map for ColdFire 5272. Important symbols are `MCFSIM_*` control/interrupt/watchdog/CS/SDRAM registers, `MCFUART_BASE*`, `MCFFEC_BASE0`, timer and DMA bases, and the dense `MCF_IRQ_*` numbering from `MCFINT_VECBASE`. Integration role is SoC-specific definitions for the 5272 port. Risk/study note: this file uses many fixed vector numbers directly; any mismatch with interrupt-controller setup code would be severe.

## `sources/bpf-next/arch/m68k/include/asm/m527xsim.h`
Purpose: SIM definitions for ColdFire 5270/5271 and also conditional 5275-specific pieces. Important symbols are two interrupt-controller spaces, two vector bases (`MCFINT_VECBASE`, `MCFINT2_VECBASE`), `MCF_IRQ_*` definitions for UART/FEC/QSPI/PIT/I2C, and large conditional GPIO/pinmux blocks for `CONFIG_M5271` vs `CONFIG_M5275`. Integration role is a shared header for related but non-identical SoCs. Risks/study notes: heavy config branching means the meaning of many macros depends on exact CPU selection; study with the relevant config in mind.

## `sources/bpf-next/arch/m68k/include/asm/m528xsim.h`
Purpose: MMIO and IRQ definitions for ColdFire 5280/5282. Important symbols are `MCFINT_*`/`MCF_IRQ_*`, SDRAM and DMA/UART/FEC/QSPI bases, a very broad GPIO register map, PIT/EPORT/QADC/GPT bases, and reset/I2C constants. Integration role is platform hardware description for 528x support. Risk/study note: the GPIO space is extensive and uses many port groups; generic aliases are convenient but hide the real bank structure.

## `sources/bpf-next/arch/m68k/include/asm/m52xxacr.h`
Purpose: shared cache/ACR policy header for ColdFire v2 cores. Important symbols are CACR and ACR bit definitions plus derived config-dependent macros such as `CACHE_TYPE`, `CACHE_INIT`, `CACHE_MODE`, `CACHE_INVALIDATE*`, and `ACR0_MODE`. Dependencies are cache Kconfig options (`CONFIG_CACHE_I/D/BOTH`) and `CONFIG_RAMBASE`. Integration role is compile-time cache policy generation for low-level startup/cache management code. Risk/study note: these macros encode hardware policy, not just register bits; wrong config values directly change caching correctness.

## `sources/bpf-next/arch/m68k/include/asm/m5307sim.h`
Purpose: SIM register map for ColdFire 5307, with conditional chip-select layout compatibility (`CONFIG_OLDMASK`). Important symbols are `MCFSIM_*` control/interrupt/CS/DRAM registers, DMA/UART/timer/I2C bases, IRQ constants, and `MCF5307_CS2..CS7` offsets. Integration role is the hardware namespace for 5307 board support and drivers. Risks/study notes: address definitions differ materially under `CONFIG_OLDMASK`; consumers must know which memory-controller model they target.

## `sources/bpf-next/arch/m68k/include/asm/m53xxacr.h`
Purpose: cache/ACR policy for ColdFire v3 cores with unified cache. Important symbols are CACR/ACR bits, cache geometry constants, `CACHE_MODE`, `CACHE_INIT`, `CACHE_INVALIDATED`, and `ACR0_MODE`. Dependencies include CPU selection (`CONFIG_M5307`, `CONFIG_M53xx`) and `CONFIG_CACHE_COPYBACK` / `CONFIG_COLDFIRE_SW_A7`. Integration role is startup-time cache configuration and later flush/push behavior. Risk/study note: unified-cache semantics differ from v2/v4 headers; DMA coherency and copyback handling depend on these macros.

## `sources/bpf-next/arch/m68k/include/asm/m53xxsim.h`
Purpose: large register-definition header for ColdFire 5329-family devices, spanning interrupt controller, UART/FEC/QSPI/timers, PLL, CCM, FlexBus, GPIO, SDRAMC, EPORT, and I2C. Important symbols include `MCFINT_*`/`MCF_IRQ_*`, `m5329EVB_setup` assembly bring-up macro, and many bitfield helpers for CCM/FBCS/GPIO/SDRAMC registers. Integration role is both low-level SoC map and a local hardware programming reference. Risks/study notes: this is one of the densest headers here; many macros are programming fields rather than plain constants, so callers need exact register width/shift discipline.

## `sources/bpf-next/arch/m68k/include/asm/m5407sim.h`
Purpose: SIM definition header for ColdFire 5407. Important symbols are the standard `MCFSIM_*` control/interrupt/CS/DRAM blocks, UART/timer/DMA/I2C bases, GPIO limits, and IRQ constants. Integration role is analogous to `m5307sim.h` but for a v4-core SoC. Risk/study note: values are similar enough to nearby families to invite accidental reuse, but cache/CPU model and some integration details differ.

## `sources/bpf-next/arch/m68k/include/asm/m5441xsim.h`
Purpose: register/IRQ map for ColdFire 5441x, including three interrupt controllers, PITs, many UARTs/I2Cs, dual FECs, RTC, GPIO, DSPI, eDMA, SDHC, and FlexCAN. Important symbols are `IOMEMBASE/IOMEMSIZE`, `MCFINT0/1/2_*` source numbers, derived `MCF_IRQ_*` values, and broad peripheral base constants. Integration role is the central SoC descriptor for a feature-rich ColdFire part. Risks/study notes: this header mixes controller-local source numbers with Linux IRQ bases across three controllers, so interrupt mapping mistakes are an obvious study target.

## `sources/bpf-next/arch/m68k/include/asm/m54xxacr.h`
Purpose: cache/ACR definitions for ColdFire v4 cores with separate instruction/data caches and optional MMU-aware ACR policy. Important symbols are CACR/ACR bit definitions, cache geometry constants, `CACHE_MODE`, `CACHE_INIT`, `CACHE_INVALIDATE*`, `ACR0_MODE..ACR3_MODE`, and `CACHE_PUSH` under copyback cases. Dependencies include `CONFIG_MMU`, `IOMEMBASE/IOMEMSIZE`, RAM config, and `CONFIG_CACHE_COPYBACK`. Integration role is boot/cache-management policy. Risk/study note: MMU and non-MMU cases are materially different; this header directly governs cacheability of internal registers and RAM.

## `sources/bpf-next/arch/m68k/include/asm/m54xxgpt.h`
Purpose: register and bitfield definitions for MCF54xx General Purpose Timers. Important symbols are indexed register macros `MCF_GPT_GMS/GCIR/GPWM/GSR(x)` and field helpers like `MCF_GPT_GMS_TMS_*`, `MCF_GPT_GMS_GPIO_*`, and status flags. Integration role is driver-facing documentation for programming timer/GPIO/capture/PWM behavior. Risk/study note: many helpers encode both values and semantic presets, so misuse of mode combinations is an implementation risk.

## `sources/bpf-next/arch/m68k/include/asm/m54xxpci.h`
Purpose: PCI host/arbiter register definitions for ColdFire 547x/548x. Important symbols are PCI config-space register addresses, DMA/FIFO window registers, `PCIGSCR_*`, `PCICAR_*`, `WXBTAR()`, `PCIIWCR_*`, arbiter macros `PACR_*`, and config-field helpers like `PCICR1_CL/LT`. Integration role is the low-level ABI for PCI host controller setup and config transactions. Risk/study note: this file is register-heavy and assumes `CONFIG_MBAR`; address-window macros deserve careful validation because they embed size/address packing rules.

## `sources/bpf-next/arch/m68k/include/asm/m54xxsim.h`
Purpose: SoC register map for ColdFire 547x/548x system integration, covering interrupt controller, UARTs, slice timers, GPIO, EPORT, pin mux, and I2C. Important symbols are `MCFICM_INTC0`, `MCFINTC_*` offsets, `MCF_IRQ_*` values, `MCFSLT_TIMER*`, GPIO aliases, and pinmux helpers such as `MCF_PAR_PSC_*`. Integration role is the main hardware-description header paired with `m54xxacr.h`/`m54xxpci.h`. Risks/study notes: PSC pin fields and GPIO IRQ base math are easy to misread; note that `FPUTYPE` and `IOMEMBASE` are also established here.

## `sources/bpf-next/arch/m68k/include/asm/mac_asc.h`
Purpose: minimal Apple Sound Chip offset/control definitions. Important symbols are buffer/control offsets like `ASC_BUF_BASE`, `ASC_CONTROL`, `ASC_ENABLE`, `ASC_MODE`, `ASC_VOLUME`, and channel/frequency helper `ASC_FREQ(chan, byte)`. Integration role is register-offset metadata for Mac sound code. Risk/study note: this header has no structs or accessors, so register width/ordering must be known by callers.

## `sources/bpf-next/arch/m68k/include/asm/mac_baboon.h`
Purpose: describes the PowerBook 190 “Baboon” custom IC relevant to media-bay and IDE-adjacent interrupt handling. Important symbols are `BABOON_BASE`, `struct baboon`, `baboon_present`, and the interrupt registration/enable/disable declarations. Integration role is a typed MMIO view and controller API for one machine-specific chip. Risk/study note: comments mark several status bits as unknown, so this interface is partly reverse-engineered.

## `sources/bpf-next/arch/m68k/include/asm/mac_iop.h`
Purpose: register map, protocol constants, and kernel message structure for Macintosh I/O Processors (SCC and ISM). Important symbols are IOP base addresses, status bits (`IOP_*`), message/channel state constants, `struct mac_iop`, `struct iop_msg`, and APIs like `iop_send_message()`, `iop_upload_code()`, and `iop_register_interrupts()`. Integration role is the contract between the kernel and auxiliary microcontrollers used on some Macs. Risks/study notes: the shared-RAM/message protocol is stateful and firmware-like; struct/register layout accuracy is critical.

## `sources/bpf-next/arch/m68k/include/asm/mac_oss.h`
Purpose: definitions for the IIfx OSS chip, which substitutes for VIA2. Important symbols are `OSS_BASE`, interrupt source indices `OSS_*`, pending-bit masks `OSS_IP_*`, `OSS_POWEROFF`, `struct mac_oss`, and the `oss_*` IRQ API. Integration role is low-level interrupt and power-control support for one Macintosh family. Risk/study note: comments imply A/UX-derived mapping; understanding actual behavior may require cross-checking machine-specific interrupt code.

## `sources/bpf-next/arch/m68k/include/asm/mac_psc.h`
Purpose: extensive reverse-engineered register map for the Apple Peripheral System Controller, especially DMA channels, interrupt-register banks, and sound DMA. Important symbols are PSC base/offset constants, the DMA register sets, sound-control/status offsets, global `psc`, and inline read/write helpers. Integration role is the MMIO contract for AV Mac peripherals such as Ethernet, SCC, floppy, SCSI, and sound. Risks/study notes: comments explicitly mark several fields as “mystery” or “suspected”; this is useful study material precisely because parts are inferred rather than vendor-documented.

## `sources/bpf-next/arch/m68k/include/asm/mac_via.h`
Purpose: comprehensive bit/register definitions for Macintosh VIA/RBV hardware and their IRQ/power/ADB/floppy/video roles. Important symbols are the many `VIA1A_*`, `VIA1B_*`, `VIA2A_*`, `VIA2B_*` bit masks, register offsets `vBuf*`/`vIFR`/`rIFR`/`rIER`, monitor-type values, globals `via1`, `via2`, `rbv_present`, and IRQ helpers like `via_register_interrupts()`. Integration role is foundational Macintosh interrupt and miscellaneous hardware control glue. Risks/study notes: comments document model-specific repurposing of bits, so any generic handling across Mac models is inherently tricky.

## `sources/bpf-next/arch/m68k/include/asm/machdep.h`
Purpose: declares machine-dependent function pointers and hooks used by generic m68k code. Important symbols are globals like `mach_init_IRQ`, `mach_get_model`, `mach_hwclk`, `mach_reset`, `mach_hd_init`, `mach_beep`, plus `hw_timer_init()` and `config_BSP()`. Integration role is late binding of board/platform operations. Risk/study note: null or partially initialized hook tables would be fatal; this header is central to platform abstraction.

## `sources/bpf-next/arch/m68k/include/asm/machines.h`
Purpose: Sun machine-type decoding constants and a simple model table entry definition. Important symbols are `struct Sun_Machine_Models`, `NUM_SUN_MACHINES`, architecture/type masks, and the `SM_*` constants for Sun3/Sun3x/Sun4/Sun4c/Sun4m. Integration role is IDPROM machine identification support. Risk/study note: this is deliberately reduced for the m68k Sun3 port, so it is not a full Sun machine catalog.

## `sources/bpf-next/arch/m68k/include/asm/machw.h`
Purpose: tiny Macintosh hardware mapping header for video memory. Important symbols are `VIDEOMEMBASE`, `VIDEOMEMSIZE`, and `VIDEOMEMMASK`. Integration role is early-memory/video mapping coordination with `head.S`. Risk/study note: the mapping contract is external; this file only codifies the chosen virtual window.

## `sources/bpf-next/arch/m68k/include/asm/macintosh.h`
Purpose: top-level Macintosh platform declarations and machine-description data. Important symbols are platform hooks (`mac_reset`, `mac_poweroff`, `mac_init_IRQ`, PRAM helpers), `struct mac_model` with many subsystem type enums, `macintosh_config`, `struct mac_booter_data`, and `mac_bi_data`. Integration role is the platform identity/config nexus for Mac68k. Risks/study notes: enum-like integer constants encode many subsystem families, so incorrect model table entries can misroute multiple drivers.

## `sources/bpf-next/arch/m68k/include/asm/macints.h`
Purpose: Mac68k IRQ namespace, including source-base partitioning and named IRQ aliases for VIA, PSC, NuBus, and Baboon. Important symbols are `VIA1_SOURCE_BASE` through `BABOON_SOURCE_BASE`, `NUM_MAC_SOURCES`, `IRQ_SRC/IRQ_IDX`, and the many `IRQ_MAC_*` aliases. Integration role is translating Macintosh interrupt-controller structure into stable Linux IRQ numbers. Risk/study note: the numbering scheme is compact and encoded by shifts/masks; off-by-8 mistakes are easy when adding new sources.

## `sources/bpf-next/arch/m68k/include/asm/math-emu.h`
Purpose: mixed C/assembly interface for the m68k floating-point emulator, including status/control-bit definitions, in-memory FP register layout, debug printing, and many assembler helper macros for user access and instruction fetch. Important symbols are `struct fp_ext`, `struct fp_data`, `FPDATA`, FPSR/FPCR bit constants, debug flags, and the assembler offsets/macros like `fp_get_fp_reg`, `getuser`, and `printf`. Dependencies include `<asm/setup.h>`, thread layout constants (`TASK_THREAD`, `THREAD_FPREG`), and `current->thread.fp`. Risks/study notes: this is ABI-coupled to both assembler and `FPSTATESIZE`; the comment explicitly warns that structure changes require synchronized offset and size updates.

## `sources/bpf-next/arch/m68k/include/asm/mc146818rtc.h`
Purpose: Atari-specific machine-dependent accessors for MC146818-style RTC registers. Important symbols are `ATARI_RTC_PORT(x)`, `RTC_ALWAYS_BCD`, and the `CMOS_READ`/`CMOS_WRITE` macros built on `atari_outb_p`/`atari_inb_p`. Integration role is supplying generic RTC code with platform read/write primitives. Risk/study note: only `CONFIG_ATARI` is covered here; the macros embed port-selection side effects.

## `sources/bpf-next/arch/m68k/include/asm/mcf8390.h`
Purpose: board-specific resource definitions for NE2000/NS8390-compatible devices on various ColdFire evaluation and appliance boards. Important symbols are `BSWAP`, `RSWAP`, `NE2000_ADDR*`, `NE2000_ODDOFFSET`, `NE2000_IRQ_VECTOR*`, and `NE2000_BYTE`, all selected by board config macros. Integration role is hardware parameterization for a shared NIC driver. Risks/study notes: this header is highly configuration-fragmented; byte/word access type and swap policy vary by board, so misconfigured builds would break device access immediately.

## `sources/bpf-next/arch/m68k/include/asm/mcf_pgalloc.h`
Purpose: ColdFire page-table allocation/free helpers for m68k MMU code. Important symbols are `pte_alloc_one_kernel`, `pte_alloc_one`, `pte_free*`, `pgd_alloc`, `pgd_free`, `pmd_populate`, and the use of `pagetable_alloc`, `pagetable_pte_ctor`, `virt_to_ptdesc`, and `swapper_pg_dir`. Integration role is the architecture implementation behind generic page-table management. Risks/study notes: allocation uses `GFP_DMA` and config-specific assumptions about page-table shape; the header explicitly states each `pgd` contains one non-allocated `pmd`, so generic MM code must honor that model.
