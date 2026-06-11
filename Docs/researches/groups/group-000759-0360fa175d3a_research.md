## `sources/bpf-next/arch/m68k/include/asm/Kbuild`
- Build metadata for `arch/m68k/include/asm`: `generated-y += syscall_table.h` marks an architecture-generated header, while `generic-y` reuses shared asm headers such as `extable.h`, `spinlock.h`, and `text-patching.h`.
- Integration role is purely Kbuild-side include plumbing; study note is that this file tells you which asm headers are architecture-owned versus inherited from generic infrastructure.

## `sources/bpf-next/arch/m68k/include/asm/MC68328.h`
- Register map header for the Motorola DragonBall MC68328 SoC. It defines raw MMIO access helpers (`BYTE_REF`, `WORD_REF`, `LONG_REF`), field pack/unpack macros (`PUT_FIELD`, `GET_FIELD`), and a very large set of fixed-address control registers for chip select, PLL/power, IRQ controller, ports, PWM, timers, SPI, UART, LCD, and RTC.
- Integration is board/driver code talking directly to DragonBall registers. Visible risks: several spelling/inconsistency issues look real and worth verification before use, including `ICR_ADRR` vs `ICR_ADDR`, `STPWCH` self-referencing `WORD_REF(STPWCH)`, `SPTWCH_CNT_SHIFT` typo, `PMNC_POL` likely intended as `PWMC_POL`, `SPIMCONT_RSPIMEN` vs later `SPIMCONT_SPIMEN`, and multiple legacy compatibility aliases that can hide which silicon generation a caller expects.

## `sources/bpf-next/arch/m68k/include/asm/MC68EZ328.h`
- Similar MMIO register definition header for the MC68EZ328, with the same access/field helper pattern and a more compact chip-select model than the older `MC68328.h`. It also adds EZ328-specific blocks such as DRAM controller and ICE/emulation registers, plus UART and LCD extensions like `NIPR`, grayscale/pixel mode controls, and watchdog integration.
- Integration role is SoC bring-up and low-level driver programming with compatibility aliases back to the `'328` naming. Risks/study notes: this file also has suspicious definitions that should be cross-checked against hardware docs, notably `IPR_ADDR` matching `ISR_ADDR` instead of the older `0xfffff310`, `STPWCH` again using `WORD_REF(STPWCH)`, and `SPTWCH_CNT_SHIFT` misspelling.

## `sources/bpf-next/arch/m68k/include/asm/MC68VZ328.h`
- VZ328 register map header, largely evolving the EZ328 layout with extra interrupt sources, more ports, second UART/SPI-related signal muxing, DRAM control, ICE, and a slightly different UART struct containing `hmark`.
- Integration is the same direct-register programming layer for VZ-based boards. Visible risks: `IMR_MPWM`/`ISR_PWM`/`IPR_PWM` refer to `PWM_IRQ_NUM`, but only `PWM1_IRQ_NUM`/`PWM2_IRQ_NUM` are defined; Port J macros are defined twice with different semantic comments; this file should be treated as historically accreted silicon support rather than a clean single-source hardware spec.

## `sources/bpf-next/arch/m68k/include/asm/adb_iop.h`
- Defines the ADB-over-IOP protocol constants for Macintosh systems using an IOP channel, plus the packed `struct adb_iopmsg` message layout.
- Dependencies are implicit: it uses `IOP_NUM_ISM` and `__u8` from other headers. Integration role is transport ABI between ADB code and IOP firmware; study note is that command/flag values are protocol-facing, not generic Linux ADB enums.

## `sources/bpf-next/arch/m68k/include/asm/amigahw.h`
- Core Amiga hardware description header. It exposes runtime hardware-presence bookkeeping (`struct amiga_hw_present` and `AMIGAHW_*` macros), chipset clocks/sizes, large hand-laid MMIO structs for `CUSTOM` and `CIA`, Zorro-II address translation helpers, chip RAM allocation APIs, and the inline `amifb_video_off()` hardware quirk helper.
- Integration is broad: framebuffer, audio, storage, RTC, and platform setup all depend on these register/feature definitions. Risk/study note: layout correctness relies on manual padding rather than `__packed`, and direct dereference macros like `amiga_custom` assume the classic Amiga fixed MMIO mapping.

## `sources/bpf-next/arch/m68k/include/asm/amigaints.h`
- Defines Amiga interrupt numbering, especially the mapping from custom chip/CIA sources into Linux IRQ space, plus raw interrupt bit masks for `INTREQR` and CIA ICR bits.
- It integrates platform IRQ setup (`amiga_init_IRQ`) with CIA-specific helpers (`cia_init_IRQ`, `cia_set_irq`, `cia_able_irq`). Study note: some IRQ constants intentionally alias aggregate and sub-source numbers, so callers need to know whether they are targeting the Amiga custom chip level or CIA-internal source.

## `sources/bpf-next/arch/m68k/include/asm/amigayle.h`
- Register definitions for the Gayle chip used on Amiga 1200-class machines, including memory-map regions for PCMCIA/IDE and the `struct GAYLE` register block.
- Integration role is low-level IDE and PCMCIA support on Gayle-based hardware. Risk/study note: the header itself warns the reverse-engineered definitions may be incomplete; it also depends on `zTwoBase` and related Amiga MMIO conventions from `amigahw.h`.

## `sources/bpf-next/arch/m68k/include/asm/amipcmcia.h`
- Thin Amiga PCMCIA helper layer on top of Gayle: exported control functions, inline status/IRQ helpers, voltage/speed enums, and CIS tuple ID constants.
- Integration role is board-specific PCMCIA socket handling. Visible behavior note: `pcmcia_ack_int()` ignores its `intreq` argument and always writes `0xf8`, so the API shape suggests per-bit ack but the implementation is whole-register style.

## `sources/bpf-next/arch/m68k/include/asm/apollohw.h`
- Apollo platform hardware map: serial controller (`SCN2681`) layout with interleaved dummy bytes, RTC structure, model/physical-address globals, fixed IO base mappings, ISA-to-memory translation, and a platform IRQ base.
- Integration is platform bring-up and legacy driver access to Apollo peripherals. Study note: several definitions rely on external initialization of `*_physaddr` globals, so the header describes access form, not final board addresses.

## `sources/bpf-next/arch/m68k/include/asm/asm-offsets.h`
- Simple bridge header that exposes generated offset constants via `<generated/asm-offsets.h>`.
- Integration role is keeping C and assembly in sync; this file itself has no logic, only inclusion indirection.

## `sources/bpf-next/arch/m68k/include/asm/asm-prototypes.h`
- Declares compiler runtime helper symbols for integer multiply/divide/modulo (`__divsi3`, `__mulsi3`, `__udivsi3`, etc.).
- Integration role is ABI support for code generation on targets that emit these helper calls; study note is that these are compiler/libgcc-facing contracts, not regular kernel APIs.

## `sources/bpf-next/arch/m68k/include/asm/atari_joystick.h`
- Public Atari joystick driver interface: init/interrupt entry points, exported mouse-button state, and `struct joystick_status` with readiness/activity flags and a wait queue.
- Integration role is between low-level IKBD/joystick code and higher input layers. Dependency note: `wait_queue_head_t` is used without including its defining header here, so include order matters.

## `sources/bpf-next/arch/m68k/include/asm/atari_stdma.h`
- Declares the ST-DMA arbitration/locking API (`stdma_try_lock`, `stdma_lock`, `stdma_release`, etc.) for Atari shared DMA hardware.
- Integration role is coordination between drivers sharing the Atari DMA engine. The key design point is that ownership is expressed by `irq_handler_t` plus opaque data, not by device structs.

## `sources/bpf-next/arch/m68k/include/asm/atari_stram.h`
- Public allocator/translation API for Atari ST-RAM, including alloc/free and phys<->virt conversion helpers plus init/reservation entry points.
- Integration role is platform memory management for DMA- or firmware-constrained memory consumers; study note is that this is a specialized pool distinct from general page allocation.

## `sources/bpf-next/arch/m68k/include/asm/atarihw.h`
- Main Atari hardware description header. It provides machine-type predicates, runtime hardware-presence bits, cache maintenance helper for DMA, delay macro via MFP access, and a very wide set of MMIO structs/macros for shifter/VIDEL, DMA/FDC, YM2149, SCSI, Falcon audio, blitter, SCC, MFP, TT SCU/RTC, ACIA, DMA sound, microwire, and RTC variants.
- Integration spans almost every Atari platform subsystem. Study notes: many helpers assume fixed physical mappings and big-endian register packing; `dma_cache_maintenance()` is a good focal point because it captures platform-specific DMA/cache coherency policy in one place.

## `sources/bpf-next/arch/m68k/include/asm/atariints.h`
- Atari interrupt source numbering and inline MFP register manipulation helpers. It maps source numbers to vectors, defines all ST-MFP/TT-MFP/SCC/VME source IDs, and provides `get_mfp_bit`/`set_mfp_bit`/`clear_mfp_bit` plus higher-level enable/disable/pending helpers.
- Integration role is platform IRQ masking/unmasking and timer use. Risk/study note: the inline helpers only operate on MFP-backed IRQ ranges and silently return for others, so SCC/VME users need separate handling.

## `sources/bpf-next/arch/m68k/include/asm/atarikb.h`
- Declares the Atari intelligent keyboard (IKBD) control API for mouse/joystick mode changes and input polling, plus callback hooks for MIDI, keyboard, and mouse consumers.
- Integration role is a narrow platform service boundary between low-level keyboard serial handling and input or MIDI drivers. The hook variables show this code predates modern notifier/input abstractions.

## `sources/bpf-next/arch/m68k/include/asm/atomic.h`
- Architecture implementation of `atomic_t` operations. It provides read/set, generated add/sub/and/or/xor helpers, return/fetch variants, small fastpaths for inc/dec/test operations, and fallback `cmpxchg`/`xchg` for non-RMW CPUs.
- Behavior depends heavily on `CONFIG_COLDFIRE` and `CONFIG_RMW_INSNS`: with CAS instructions it uses lockless retry loops, otherwise it disables local IRQs. Study note: the header explicitly assumes no SMP m68k systems, so these semantics are UP-only and rely on interrupt exclusion rather than inter-CPU ordering.

## `sources/bpf-next/arch/m68k/include/asm/bitops.h`
- m68k-specific bit operations with instruction selection by CPU family: ColdFire uses register-based `bset/bclr/bchg`, simple 68k uses memory forms, and newer cores can use bitfield instructions (`bfset/bfclr/bfchg`, `bfffo`) for dynamic bit positions and find-first operations.
- Integration role is the arch backend for `<linux/bitops.h>`. Important study notes are the big-endian bit-numbering transform (`nr ^ 31`) and the split between atomic test/set/clear/change operations and generic non-atomic helpers included at the end.

## `sources/bpf-next/arch/m68k/include/asm/blinken.h`
- Very small hp300-specific LED helper that toggles front-panel LEDs through a fixed MMIO byte address, gated by `MACH_IS_HP300`.
- Integration role is cosmetic/status indication during platform operation. Risk is minimal; the only stateful contract is the exported `hp300_ledstate` shadow copy.

## `sources/bpf-next/arch/m68k/include/asm/bootinfo.h`
- Wrapper over the UAPI bootinfo record definitions, with optional kernel-side helpers for persisting bootinfo and rewriting a U-Boot command line.
- Integration role is early boot/platform setup. The stubs under `!CONFIG_BOOTINFO_PROC` and `!CONFIG_UBOOT` keep callers simple by making these features compile-time optional no-ops.

## `sources/bpf-next/arch/m68k/include/asm/bootstd.h`
- Defines a trap-based bootloader system call ABI: syscall numbers (`__BN_*`) and `_bsc0`..`_bsc5` macros that generate wrappers using `trap #2` and m68k register calling conventions.
- Integration role is code running under a specific bootloader monitor rather than normal Linux syscall ABI. Risks/study notes: it expects `errno` to exist in the including context, hard-codes `%d0`..`%d5` usage, and treats return values in `[-64,-1]` as bootloader errors.

## `sources/bpf-next/arch/m68k/include/asm/bug.h`
- Defines arch `BUG()` only for MMU kernels with `CONFIG_BUG`, using `__builtin_trap()` on most m68k and `panic("BUG!")` on Sun3 when trap-based behavior is not used.
- Integration role is standard kernel assertion/termination. Study note: `CONFIG_DEBUG_BUGVERBOSE` controls whether `pr_crit()` file/line logging is emitted before the trap.

## `sources/bpf-next/arch/m68k/include/asm/bvme6000hw.h`
- Hardware register/address definitions for the BVME6000 platform: PIT/RTC layouts, Ethernet/SCSI/SCC/RTC interrupt numbers, config-switch bits, and address-control registers.
- Integration role is board-specific driver/platform code. The padded MMIO structs are clearly designed to match sparse byte-lane hardware layout, so any consumer should avoid taking liberties with packing assumptions.

## `sources/bpf-next/arch/m68k/include/asm/cache.h`
- Defines the L1 cache line size (`16` bytes) and uses it as `ARCH_DMA_MINALIGN`.
- Integration role is generic alignment plumbing for allocators and DMA-safe buffers; there is no CPU branching here.

## `sources/bpf-next/arch/m68k/include/asm/cacheflush.h`
- Thin selector header that chooses MMU or no-MMU cacheflush implementation based on `__uClinux__`.
- Integration role is include-path abstraction; the real behavior lives in `cacheflush_mm.h` and `cacheflush_no.h`.

## `sources/bpf-next/arch/m68k/include/asm/cacheflush_mm.h`
- Full MMU cache maintenance implementation. It provides ColdFire whole-cache and line-push helpers, generic `flush_icache`, extern range/page push/clear hooks, cache flush macros for MM/VMA/page transitions, and user-page copy helpers that pair memcpy with icache invalidation.
- Integration role is VM, exec, DMA, and JIT-like coherency. Study notes: behavior is strongly CPU-class dependent (`CPU_IS_COLDFIRE`, `CPU_IS_040_OR_060`, 020/030 CACR flushing), and some operations on ColdFire degenerate to broad cache invalidation because fine-grained clear is unavailable.

## `sources/bpf-next/arch/m68k/include/asm/cacheflush_no.h`
- no-MMU/ColdFire cache maintenance implementation with whole-cache invalidate/push operations and generic fallback inclusion.
- Integration role is much simpler than the MMU variant: range arguments to `cache_push()` and `cache_clear()` are ignored and translated into whole-cache operations. That is the main semantic caveat when reading code shared between MMU and NOMMU builds.

## `sources/bpf-next/arch/m68k/include/asm/cachetype.h`
- Declares `cpu_dcache_is_aliasing()` as always `true`.
- Integration role is informing generic MM code about cache aliasing behavior; this is a deliberately conservative arch-wide answer.

## `sources/bpf-next/arch/m68k/include/asm/checksum.h`
- Architecture checksum backend when `CONFIG_GENERIC_CSUM` is off: extern block copy/checksum helpers plus inline assembly implementations of `ip_fast_csum`, `csum_fold`, pseudo-header checksums, and IPv6 checksum folding.
- Integration role is network stack hot paths. The comments explicitly call out alignment expectations, so this is performance-sensitive code with ABI-visible behavior but nontrivial assumptions about word boundaries and m68k carry propagation.

## `sources/bpf-next/arch/m68k/include/asm/cmpxchg.h`
- Implements `arch_xchg` and `arch_cmpxchg` using either CAS instructions (`CONFIG_RMW_INSNS`) or local IRQ exclusion, plus generic local 64-bit cmpxchg glue.
- Integration role is the primitive layer used by atomics, locks, and generic cmpxchg helpers. Study note: invalid operand sizes are routed to external error helpers, so size checking is deferred until compile/runtime rather than fully macro-guarded.

## `sources/bpf-next/arch/m68k/include/asm/coldfire.h`
- ColdFire configuration header exposing build-time CPU clock (`MCF_CLK`) and optional relocatable peripheral base registers (`MCF_MBAR`, `MCF_IPSBAR`).
- Integration role is low-level SoC code needing the configured CPU/peripheral base. The main risk is compile-time only: missing `CONFIG_CLOCK_FREQ` triggers a hard preprocessor error.

## `sources/bpf-next/arch/m68k/include/asm/config.h`
- Declares per-machine bootinfo parsers and platform `config_*()` entry points for the major m68k subarchitectures.
- Integration role is central platform selection during early boot. Dependency note: it assumes `struct bi_record` is already visible via the include chain.

## `sources/bpf-next/arch/m68k/include/asm/contregs.h`
- Constant definitions for Sun control-space and MMU-related alternate-address-space registers, covering sun3/sun4/sun4c style control mappings and some CPU-specific MMU registers.
- Integration role is low-level Sun m68k MMU/control code. This is pure address metadata; all semantics come from consumers that perform alternate-space accesses.

## `sources/bpf-next/arch/m68k/include/asm/current.h`
- Defines how `current` is obtained: on MMU systems it is a dedicated register variable in `%a2`; on no-MMU systems it is derived from `current_thread_info()->task`. It also exposes `current_stack_pointer` bound to `%sp`.
- Integration role is ubiquitous task-context access. Study note: the MMU path reserves a general register globally, which informs the assembly entry code and calling conventions elsewhere in the arch.

## `sources/bpf-next/arch/m68k/include/asm/delay.h`
- Busy-wait delay implementation based on `loops_per_jiffy`, with ColdFire-specific loop alignment and two arithmetic strategies depending on whether the CPU has 32x32->64 multiply/divide support.
- Integration role is `udelay()`/`ndelay()` primitives. Study notes: `udelay()` hard-rejects constants above `20000` via `__bad_udelay()`, and the ColdFire alignment trick uses a chosen filler instruction instead of `nop` for cycle and bus-timing reasons.

## `sources/bpf-next/arch/m68k/include/asm/div64.h`
- Implements `do_div()` with native long division instructions on capable m68k CPUs, otherwise falls back to generic helpers.
- Integration role is generic 64/32 division support in kernel code. The implementation splits a `u64` via a union into two 32-bit words and performs upper/lower division steps, so endianness and codegen assumptions are baked into the macro.

## `sources/bpf-next/arch/m68k/include/asm/dma.h`
- Minimal arch DMA header defining `MAX_DMA_ADDRESS` as `PAGE_OFFSET`.
- Integration role is satisfying generic allocator/DMA API expectations on m68k; the comment makes clear this is mostly placeholder plumbing.

## `sources/bpf-next/arch/m68k/include/asm/dsp56k.h`
- Userspace ABI definitions for the DSP56k driver: upload and host-flag structs plus small integer ioctl command numbers.
- Integration role is ioctl contract between user programs and the DSP driver. Study note: these are legacy-style raw command numbers rather than `_IO*` encodings, and `__user` appears without local includes.

## `sources/bpf-next/arch/m68k/include/asm/dvma.h`
- Sun m68k DVMA support header. It exposes core mapping/allocation APIs, then splits into Sun3 and Sun3x variants with different address translation macros, DVMA regions, and on Sun3x a large set of SBus DMA register/bit definitions plus helper macros.
- Integration role is DMA address translation and onboard SCSI/ethernet DMA control. Risks/study notes: the Sun3x section pulls in sparc-named types/macros (`Linux_SBus_DMA`, `sparc_dma_*`) and relies on external helpers not declared here, so it is a cross-arch heritage interface rather than a clean m68k-only abstraction.

## `sources/bpf-next/arch/m68k/include/asm/elf.h`
- ELF ABI description for m68k: relocation numbers, general/fp register set typedefs, arch checks, core-dump register copy mapping, FDPIC register initialization, page size selection, and ET_DYN base address.
- Integration role is exec, core dumping, dynamic loader conventions, and FDPIC support. Study note: `ELF_CORE_COPY_REGS` depends on `struct switch_stack` and the exact trap-frame layout, tying this header closely to `ptrace.h` and `entry.h`.

## `sources/bpf-next/arch/m68k/include/asm/entry.h`
- Defines exception/syscall stack layout and the assembly/C save-restore macros used on entry/exit paths. It has separate logic for ColdFire vs classic m68k, plus a special software-USP path for older ColdFire cores lacking separate supervisor/user stack pointers.
- Integration role is central trap handling, syscall entry, and context switching. Key study points are the reserved `%a2` `current` convention on MMU kernels, the `ALLOWINT` IPL mask difference for Atari-only builds, and the way `SAVE_ALL_*` encodes whether a frame originated from a syscall (`orig_d0`) or interrupt (`-1` sentinel).

## `sources/bpf-next/arch/m68k/include/asm/fbio.h`
- Large SunOS-compatible framebuffer ioctl ABI header: framebuffer type enums, colormap/cursor/WID structs, ioctl numbers, and many mmap offsets for cg6/tcx/cg14/leo-style hardware.
- Integration role is userspace ABI compatibility and low-level fb driver interface. Dependency note: several referenced types/macros such as `struct fbcurpos` come from elsewhere, and the header also carries kernel-only 32-bit compat structs for translated ioctl handling.

## `sources/bpf-next/arch/m68k/include/asm/flat.h`
- NOMMU flat-binary support hook that includes the generic flat ABI and defines `FLAT_PLAT_INIT(regs)` to seed register `d5` with `current->mm->start_data` when available.
- Integration role is executable loader ABI setup for uClinux-style flat binaries. Study note: the register choice is architecture-specific process startup convention, not a generic flat-loader rule.
