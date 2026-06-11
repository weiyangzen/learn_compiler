## `sources/bpf-next/arch/mips/include/asm/jazz.h`
Legacy Jazz/PICA platform MMIO map header for MIPS. It defines fixed virtual register addresses, IRQ/DMA numbers, device base addresses, LED segment encodings, keyboard register layouts, DRAM config bitfields, and inline MMIO helpers such as `pica_set_led()` and `r4030_{read,write}_reg{16,32}()`. Dependencies are mostly generic MIPS IRQ/CPU constants plus inline asm barriers; integration-wise this is the contract used by board, timer, DMA, keyboard, and bus-support code. Risks/study notes: addresses are explicitly virtual/TLB-wired rather than raw physical, `dram_configuration` is endianness-sensitive, and the `keyboard_hardware` alias is marked as temporary and not RC3xxx-ready.

## `sources/bpf-next/arch/mips/include/asm/jazzdma.h`
Public interface for the Jazz R4030 virtual DMA layer. Important symbols are the `vdma_*` allocator/translation/control APIs, page-table geometry (`VDMA_PAGESIZE`, `VDMA_PGTBL_ENTRIES`), `VDMA_PGTBL_ENTRY`, and R4030 per-channel register/bit definitions. It depends on a matching `jazzdma.c` implementation and on `jazz.h`-style R4030 MMIO conventions; its role is to give drivers a stable abstraction over the translation-table-backed DMA engine. Risks/study notes: the API mixes physical and logical address spaces, page macros only claim correctness for physical addresses, and mode/enable bits are tightly hardware-specific.

## `sources/bpf-next/arch/mips/include/asm/jump_label.h`
MIPS arch glue for static keys / jump labels. Core pieces are `arch_static_branch()`, `arch_static_branch_jump()`, ISA-dependent instruction mnemonic selection (`B_INSN`, `J_INSN`), `JUMP_LABEL_NOP_SIZE`, and `struct jump_entry`. It depends on `linux/types.h`, `asm/isa-rev.h`, `asm goto`, and external patching support such as `jump_label_apply_nops()`, and it integrates with the kernel’s generic jump-label machinery by emitting `__jump_table` records. Risks/study notes: encoding varies across microMIPS/ISA revision/config width, so toolchain/ISA mismatches would be high-impact.

## `sources/bpf-next/arch/mips/include/asm/kdebug.h`
Minimal MIPS kdebug notifier header. Its only substantive content is `enum die_val`, which standardizes reason codes such as `DIE_OOPS`, `DIE_PAGE_FAULT`, `DIE_BREAK`, and uprobe/MSA/FPU variants. Dependency surface is tiny (`linux/notifier.h`), and its integration role is ABI-like: consumers share these numeric event categories across trap/debug paths. Study note: this file is vocabulary, not behavior.

## `sources/bpf-next/arch/mips/include/asm/kexec.h`
MIPS kexec/crash-kernel arch header. It defines broad memory limits, `KEXEC_CONTROL_PAGE_SIZE`, `KEXEC_ARCH`, `MAX_NOTE_BYTES`, and `crash_setup_regs()`, plus externs for machine hooks, SMP coordination buffers, and reboot/jump helpers under `CONFIG_KEXEC_CORE`. Dependencies include `asm/stacktrace.h` for `prepare_frametrace()` and whatever provides `memcpy`; integration-wise it bridges generic kexec code to MIPS-specific register capture and machine shutdown paths. Risks/study notes: control-page sizing reserves board-specific slack, and behavior is heavily config- and platform-hook-driven.

## `sources/bpf-next/arch/mips/include/asm/kgdb.h`
Architecture contract for MIPS KGDB. It computes GDB register width from `_MIPS_ISA`/`CONFIG_32BIT`, defines packet/register constants (`BUFMAX`, `DBG_MAX_REG_NUM`, `BREAK_INSTR_SIZE`), and declares trap/breakpoint entry points. Dependencies are kernel-only and tied to `asm/sgidefs.h`, `struct pt_regs`, and low-level exception vectors; integration role is the register-layout and trap ABI between KGDB core and MIPS exception handling. Risks/study notes: `NUMREGBYTES`/`NUMCRITREGBYTES` use `sizeof(GDB_SIZEOF_REG)` even though `GDB_SIZEOF_REG` is already a `sizeof(...)` macro, which is worth validating because it can silently skew layout assumptions.

## `sources/bpf-next/arch/mips/include/asm/kprobes.h`
MIPS-specific Kprobes support layer. It aliases `union mips_instruction` as `kprobe_opcode_t`, defines cache-flush behavior for instruction slots, and provides MIPS-only bookkeeping structures such as `arch_specific_insn`, `prev_kprobe`, and `kprobe_ctlblk` for branch-delay emulation state. Dependencies include generic kprobes, ptrace/types, cache flush, `kdebug.h`, and MIPS instruction decoding headers; its integration role is to adapt generic probe insertion/removal/fault handling to MIPS execution semantics. Risks/study notes: delay slots and multi-word instruction handling (`MAX_INSN_SIZE 2`) are the main correctness hazards.

## `sources/bpf-next/arch/mips/include/asm/kvm_host.h`
Main MIPS KVM architecture header. It defines KVM one-reg CP0 IDs, VM/VCPU stats, guest CP0 register naming, TLB helpers/macros, `struct kvm_vcpu_arch`, `struct kvm_arch`, atomic guest-CP0 update helpers, a large macro-generated accessor framework for saved vs VZ hardware state, capability helpers for FPU/MSA, the callback vtable, and many KVM/MMU/TLB/timer/emulation entry points. Dependencies are broad: generic KVM headers, MIPS CP0/FPU/instruction headers, per-CPU state, timers, and config-specific blocks such as Loongson IPI support; integration-wise this is the architectural spine connecting VCPU state, CP0 virtualization, exit handling, MMIO emulation, and timer delivery. Risks/study notes: behavior splits sharply between software-saved and VZ hardware-backed guest state, the accessor macros are dense but central, and `kvm_is_ifetch_fault()` explicitly uses a heuristic that is not exact for MIPS16/microMIPS.

## `sources/bpf-next/arch/mips/include/asm/kvm_types.h`
Tiny arch KVM tuning header. It only sets `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE` to `4`, which influences generic KVM memory-cache sizing for MIPS. No meaningful dependencies beyond inclusion by KVM core. Study note: this is a policy knob, not a behavioral implementation.

## `sources/bpf-next/arch/mips/include/asm/linkage.h`
MIPS linkage/alias helper header. It provides `cond_syscall(x)` for weak-linking missing syscalls to `sys_ni_syscall` and `SYSCALL_ALIAS(alias, name)` for assembler-level symbol aliases. Dependency footprint is minimal (`asm/asm.h` for assembler builds); integration role is build/link-time symbol plumbing rather than runtime logic. Study note: these macros matter when tracing syscall ABI exposure and fallback behavior.

## `sources/bpf-next/arch/mips/include/asm/local.h`
MIPS implementation of `local_t` built on `atomic_long_t`. It provides the usual local counter API plus LL/SC-backed `local_add_return()` and `local_sub_return()`, cmpxchg helpers, and raw per-CPU-style macros such as `__local_inc`. Dependencies include atomics, cmpxchg, compiler/asm helpers, interrupt save/restore, and the `kernel_uses_llsc` runtime capability; integration-wise it is the arch implementation behind local reference/counter patterns. Risks/study notes: the fast paths are LL/SC vs IRQ-disabled fallbacks, and `__local_dec(l)` expands to increment rather than decrement, which is a visible macro-level hazard to verify.

## `sources/bpf-next/arch/mips/include/asm/maar.h`
MAAR helper API for Memory Accessibility Attribute Registers. The key pieces are the `platform_maar_init()` contract, `write_maar_pair()`, `maar_init()`, `struct maar_config`, and `maar_config()`. Dependencies are CP0 MAAR register helpers and hazard barriers from `mipsregs.h`/`hazards.h`; integration role is safe programming of MAAR ranges, including XPA upper-address handling when enabled. Risks/study notes: address alignment rules are enforced with `BUG_ON()`, and the semantics are very register-format-specific.

## `sources/bpf-next/arch/mips/include/asm/mach-ath25/ath25_platform.h`
Board-data ABI for ATH25 platforms. It defines the flash-resident `struct ath25_boarddata` with magic/revision/flags, GPIO assignments, frequencies, MAC addresses, and pseudo-PCI identity, plus `struct ar231x_board_config` for MAC/radio handoff. Dependencies include `linux/etherdevice.h` for `ETH_ALEN`; integration-wise this is shared board metadata consumed by early platform and networking code. Risks/study notes: the file explicitly warns that the layout is shared across operating systems and should not change lightly, so structure layout is compatibility-sensitive.

## `sources/bpf-next/arch/mips/include/asm/mach-ath25/cpu-feature-overrides.h`
ATH25 SoC-specific CPU feature override table. It hardcodes capabilities for AR531x/AR231x MIPS 4Kc/4KEc cores, with a notable `CONFIG_SOC_AR5312` split disabling `cpu_has_llsc` for affected revisions. There are no runtime dependencies; integration role is compile-time specialization of generic MIPS code paths. Study note: this file is where arch-wide code learns that these SoCs are 32-bit, no-FPU, mostly MIPS32r1/r2 class cores.

## `sources/bpf-next/arch/mips/include/asm/mach-ath79/ar71xx_regs.h`
Large register map for AR71xx/AR724x/AR913x/AR93xx/QCA95xx/QCA956x families. It defines peripheral base addresses, register offsets, bitfields, reset/PLL/GPIO/SPI/MII/GMAC/DDR/SRIF constants, revision IDs, hidden MAC config registers, and SoC-variant-specific capability knobs. Dependencies are only generic types/MMIO/bit ops, but integration-wise this header is the central symbolic map used by nearly every low-level ATH79 driver and board file. Risks/study notes: many names are variant-specific or reused across related SoCs, so correct SoC gating is essential when reading or programming registers.

## `sources/bpf-next/arch/mips/include/asm/mach-ath79/ar933x_uart.h`
Compact AR933X UART register definition header. It provides register offsets, FIFO/region sizes, bit masks for data/control/clock/interrupt registers, and parity/interface/flow-control encodings. Dependencies are only generic bit macros; integration role is a hardware-description layer for the AR933X UART driver. Study note: the clock step mask is defined twice with the same value, which is harmless but worth noticing when auditing register docs against code.

## `sources/bpf-next/arch/mips/include/asm/mach-ath79/ath79.h`
Common ATH79 platform identity and reset/PLL access header. It defines `enum ath79_soc_type`, global SoC identity variables, many `soc_is_*()` helpers, DDR/PCI setup prototypes, and small MMIO helpers for `ath79_pll_base` and `ath79_reset_base`. Dependencies are generic MMIO/types; integration role is the lightweight platform API used by ATH79 init and drivers to branch on SoC model and access reset/clock blocks. Risks/study notes: all SoC tests are enum-driven, so correctness depends on earlier detection code setting `ath79_soc`/`ath79_soc_rev`.

## `sources/bpf-next/arch/mips/include/asm/mach-ath79/cpu-feature-overrides.h`
Compile-time CPU feature matrix for ATH79-class Atheros SoCs. It hardcodes a 32-bit MIPS32r1/r2, no-FPU, LL/SC-capable profile with explicit cache-line sizes and aliasing behavior. No runtime logic appears here; integration role is to steer generic MIPS code generation and feature selection for ATH79 builds. Study note: unlike ATH25, this profile enables MIPS16 and watch/prefetch support.

## `sources/bpf-next/arch/mips/include/asm/mach-ath79/irq.h`
ATH79 IRQ numbering layout. It defines CPU, misc, PCI, IP2, and IP3 IRQ bases/counts, total `NR_IRQS`, and convenience macros for mapping offsets into global IRQ numbers before including `mach-generic/irq.h`. Integration role is namespace partitioning across interrupt controllers. Study note: this file is pure numbering policy, but it is foundational for driver IRQ references.

## `sources/bpf-next/arch/mips/include/asm/mach-ath79/kernel-entry-init.h`
ATH79-specific early assembly setup for kernel entry. The `kernel_entry_setup` macro rewrites `CP0_CONFIG` coherency bits to switch KSEG0 from write-through/no-write-allocate to cacheable noncoherent write-back/write-allocate; `smp_slave_setup` is empty. Dependencies are CP0 register/constant names available to assembler, and the integration role is extremely early boot performance/sanity tuning. Risk/study note: it intentionally overrides bootloader state.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1000.h`
Massive Alchemy Au1x00 platform definition header. It includes IRQ-numbering schemes, common clock names, peripheral physical base addresses, GPIC/SDRAM/static-bus/SYS/PCI register definitions, many SoC-specific interrupt enums, plus a substantial set of inline helpers for SYS/static-memory MMIO, CPU revision typing, UART enable/putchar, GPIO/pinfunc support hooks, USB control, PCI platform data, and power-management entry points. Dependencies span generic IO/IRQ/delay/types plus CP0 PRID helpers; integration-wise this is the umbrella contract for Au1000/Au1100/Au1500/Au1550/Au1200/Au1300 board and driver code. Risks/study notes: it mixes multiple SoC generations in one file, several helpers encode revision-specific errata handling (`au1xxx_cpu_has_pll_wo()`, `au1xxx_cpu_needs_config_od()`), and many addresses/IRQs are only valid for subsets of chips.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1000_dma.h`
Classic Au1000 DMA controller API and register map. It defines per-channel mode/count/address register offsets, DMA mode bits and device IDs, `struct dma_chan`, public allocation APIs, a global spinlock, and a set of inline helpers for enabling buffers, starting/stopping, programming modes/addresses/counts, and reading residue/status. Dependencies include MMIO, spinlocks, delays, and an out-of-line `dma.c`; integration role is the direct control surface for the non-descriptor Au1000 DMA engine. Risks/study notes: channel validity is runtime-checked, stop/disable depends on polling `DMA_HALT`, and APIs assume intimate knowledge of FIFO width, direction, and physical addresses.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1100_mmc.h`
Register and platform-data header for the Au1100 MMC/SD controller. It exposes `struct au1xmmc_platform_data` callbacks for card-detect/power/RO handling and LED association, then enumerates base addresses, register offsets, and detailed bitfields for config/status/command blocks. Dependencies include `linux/leds.h`; integration role is a driver-facing hardware contract for the Au1100/Au1x MMC host. Risks/study notes: the bit naming is very raw/datasheet-like, so consumers must apply their own sequencing and error handling carefully.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1200fb.h`
Minimal platform-data header for the Au1200 framebuffer driver. `struct au1200fb_platdata` supplies `panel_index`, `panel_init`, and `panel_shutdown` callbacks. Integration role is board-to-driver handoff for display panel selection and lifecycle. Study note: no register definitions or policy are included here.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1550_spi.h`
Platform-data contract for the Au1550 PSC SPI controller driver. `struct au1550_spi_info` carries the PSC input clock, chipselect count, and board-provided activate/deactivate chipselect hooks with polarity handling. Integration role is narrow but important: board code owns external chipselect wiring policy. Risk/study note: correctness depends on board callbacks matching electrical polarity and timing expectations.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1550nd.h`
Simple platform-data header for the Au1550 NAND driver. `struct au1550nd_platdata` provides partition tables, partition count, and bus width (`devwidth`). It depends on MTD partition types and integrates board NAND topology into the driver. Study note: this is effectively a small ABI between board files and the NAND controller driver.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1xxx_dbdma.h`
Descriptor-based DMA controller definition header for later Alchemy parts. It declares global/channel/descriptor structs (`dbdma_global_t`, `au1x_dma_chan_t`, `au1x_ddma_desc_t`), command/status bitfields, SoC-specific device IDs, descriptor pointer/address macros, runtime device/channel tables, and the exported DBDMA management API (`chan_alloc`, ring alloc, put/get buffers, start/stop/reset, custom device registration). Dependencies are generic kernel types/spinlocks plus external controller code; integration-wise this is the full programming model for Au1550/Au1200/Au1300 descriptor DMA. Risks/study notes: descriptor alignment and physical-pointer encoding are critical, command semantics are dense, and custom device IDs are encoded into a special namespace via macros.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1xxx_eth.h`
Small platform-data header for Alchemy Ethernet MACs. `struct au1000_eth_platform_data` captures PHY addressing/search policy, IRQ, bus ID, static config, and the MAC address; `au1xxx_override_eth_cfg()` allows board code to override defaults. Integration role is board-to-MAC driver configuration. Study note: this file is only about external PHY topology, not MAC registers.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1xxx_psc.h`
Comprehensive register/bit definition header for the Alchemy PSC blocks across AC97, I2S, SPI, and SMBus modes. It starts with common PSC select/control registers, then defines mode-specific offsets, status/event/mask bits, typed MMIO layouts for I2S/SPI, transfer-width/baud/slot/word-length helpers, and protocol-control flags. Dependencies are minimal because this is mostly symbolic hardware description; integration role is a shared datasheet-to-code layer for multiple PSC protocol drivers. Risks/study notes: one hardware block multiplexes several protocol personalities, so mode selection and register interpretation must stay consistent.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/cpu-feature-overrides.h`
Compile-time CPU feature table for Alchemy Au1x00 builds. It pins a mostly MIPS32r1, no-FPU/no-VZ/no-EVA, 32-byte-cache-line profile with explicit cache and exception capabilities. No runtime logic is present; integration role is steering generic MIPS subsystems away from unsupported features. Study note: the file is intentionally conservative and disables many later MIPS architectural options.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/gpio-au1000.h`
GPIO helper layer for Au1000/Au1500/Au1100/Au1550/Au1200 non-GPIC GPIO blocks. It defines GPIO namespaces, register offsets for SYS/GPIO2 blocks, SoC-specific GPIO<->IRQ mapping helpers, GPIO1/GPIO2 direction/value operations, shared-interrupt control for GPIO2, and wrapper functions that dispatch by detected CPU type. Dependencies include `au1000.h`, raw MMIO, IRQ save/restore, and CPU-type detection; integration role is pre-gpiolib and low-level GPIO/IRQ support. Risks/study notes: mappings differ substantially by SoC, GPIO2 shared-interrupt semantics are special-cased, and some functionality relies on prior block enable/input-enable writes.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/gpio-au1300.h`
GPIO helper layer for the Au1300 GPIC-style controller. It provides simple raw MMIO accessors for get/set/direction, IRQ<->GPIO conversion, validity checks gated by `alchemy_get_cputype()`, and a helper to read hardware-latched initial levels for GPIO0-63. Dependencies are `addrspace.h`, `io.h`, and `au1000.h`; integration role is the low-level board/driver interface for the GPIC-backed GPIO block. Risk/study note: it assumes banked 32-bit register layout and only the Au1300 case is accepted.

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/prom.h`
PROM/environment interface declarations for Au1x00 boot code. It exposes `prom_argc`, `prom_argv`, `prom_envp`, plus helpers for command-line initialization, env lookup, and extracting an Ethernet address. Integration role is early boot firmware handoff. Study note: all behavior is external; this header just fixes the visible interface.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm47xx/bcm47xx.h`
Core BCM47xx platform identity header. It defines the bus-type enum (`SSB` vs `BCMA` depending on config), a tagged union holding the active bus object, global bus/bus-type externs, and `bcm47xx_set_system_type()`. Dependencies are Broadcom SSB/BCMA/NVRAM/SPROM headers; integration role is to abstract the platform’s underlying on-chip bus choice for later init code. Risks/study notes: available enum/union members are config-gated, so build-time options directly change the visible API surface.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm47xx/bcm47xx_board.h`
BCM47xx board-identification vocabulary. It enumerates a large set of known boards across vendors, defines `BCM47XX_BOARD_MAX_NAME`, and declares detection/query helpers. Integration role is standardized board identity for platform quirks and naming. Study note: the enum itself is effectively a compatibility list shared by detection and board-specific behavior.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm47xx/cpu-feature-overrides.h`
BCM47xx compile-time CPU feature overrides. It sets a base 4K-class 32-bit profile, but several features (`cpu_has_watch`, `cpu_has_mips32r2`, `cpu_has_dsp`, `cpu_has_vint`, cache-line size, perf-counter interrupt bit) depend on whether the build targets BCMA-only or SSB-only. Integration role is compile-time specialization of generic MIPS code for Broadcom platform variants. Risks/study notes: mixed `CONFIG_BCM47XX_BCMA`/`CONFIG_BCM47XX_SSB` cases are intentionally special, so this header deserves scrutiny when platform support combinations change.

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_board.h`
Minimal BCM63xx board setup interface. It declares `board_get_name()`, `board_prom_init()`, `board_setup()`, and `board_register_devices()`. Integration role is the outward-facing contract between generic arch code and BCM63xx board support. Study note: this file contains no policy or data definitions, only lifecycle hooks.
