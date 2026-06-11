## `sources/bpf-next/arch/m68k/68000/bootlogo.h`
- Purpose: embeds a 160x160 monochrome/paletted boot logo bitmap for 68000-class platforms that enable early LCD setup.
- Important symbols: `bootlogo_width`, `bootlogo_height`, and `bootlogo_bits[]`; `bootlogo_bits` is marked `__aligned(16)`, which is relevant for framebuffer/LCD DMA friendliness and linker layout.
- Dependencies/integration: includes `<linux/compiler.h>` for `__aligned`; referenced from `m68328.c` and `head.S` when `CONFIG_PILOT` or `CONFIG_INIT_LCD` is enabled.
- Risks/study notes: this is raw generated asset data with no format metadata beyond width/height; any consumer must already know pixel packing and expected stride. Changes here directly affect ROM size and early-boot display contents.

## `sources/bpf-next/arch/m68k/68000/dragen2.c`
- Purpose: board-specific early hardware init for the Dragon Engine II (`CONFIG_DRAGEN2`) and board reset implementation.
- Important symbols: `dragen2_reset()` hard-disables IRQs, optionally powers down LCD/backlight, then executes a `reset` and jumps through ROM vectors at `0x04000000`; `init_dragen2()` installs `mach_reset` and configures chip selects, CS8900 Ethernet GPIOs, interrupt polarity, and optional LCD controller registers.
- Dependencies: relies on `machdep` hooks (`mach_reset`), DragonBall register definitions from `<asm/MC68VZ328.h>`, board helpers from `"m68328.h"`, and `screen_bits` from `"screen.h"` when `CONFIG_INIT_LCD` is set.
- Integration role: selected indirectly by `config_BSP()` in `m68328.c`; this is the per-board layer beneath the generic 68000 startup/interrupt/timer code.
- Risks/study notes: contains busy-wait reset timing (`for (i = 0; i < 32000; ++i);`), hard-coded physical addresses and GPIO semantics, and no readback/acknowledgement on most register writes. LCD init differs from `head.S` early-boot LCD paths, so display state can change across boot stages.

## `sources/bpf-next/arch/m68k/68000/entry.S`
- Purpose: core 68000 non-MMU exception, syscall, interrupt, and context-switch entry code.
- Important symbols: `system_call`, `ret_from_exception`, `resume`, `bad_interrupt`, `inthandler1`..`inthandler7`, generic `inthandler`, and `getthreadinfo` macro. Syscall tracing is handled in `do_trace`; invalid syscalls return `-ENOSYS`.
- Dependencies: uses ABI/frame offsets from `<asm/asm-offsets.h>` and `<asm/entry.h>`, thread flags from `thread_info`, and external C helpers such as `set_esp0`, `syscall_trace_enter/leave`, `do_notify_resume`, and `process_int`.
- Integration role: wired into vector tables by `ints.c` and `romvec.S`; `resume` is the low-level task switch path storing/restoring `THREAD_SR`, `THREAD_KSP`, and `THREAD_USP`.
- Risks/study notes: interrupt handlers are largely duplicated per autovector level, passing fixed vector numbers 65..71 into `process_int()`. Correctness depends on exact `PT_OFF_*`/`THREAD_*` offsets and save/restore macros; any struct layout drift is ABI-critical.

## `sources/bpf-next/arch/m68k/68000/head.S`
- Purpose: common early boot/startup path for 68000-core CPUs, including PLL setup, optional ROM/XIP relocation, BSS clearing, and initial stack/kernel entry.
- Important symbols/config: exported `_start`, `_rambase`, `_ramvec`, `_ramstart`, `_ramend`; `RAMEND` depends on `CONFIG_MEMORY_RESERVE`; conditional code covers `CONFIG_PILOT`, `CONFIG_INIT_LCD`, `CONFIG_ROMKERNEL`, `CONFIG_ROMFS_FS`, `CONFIG_RAMKERNEL`, and several CPU families.
- Dependencies: startup constants come from Kconfig (`CONFIG_RAMBASE`, `CONFIG_RAMSIZE`, `CONFIG_VECTORBASE`); optional `bootlogo_bits` is referenced directly for early LCD splash.
- Integration role: initializes boot-time RAM metadata consumed later by C code, copies init/data from ROM to RAM for XIP boots, optionally relocates ROMFS above BSS, then sets `sp` to `init_thread_union + THREAD_SIZE` and calls `start_kernel`.
- Risks/study notes: heavy use of hard-coded MMIO addresses and hand-written relocation logic. Early LCD setup differs between `CONFIG_PILOT` and non-Pilot paths. Any mismatch between linker symbols (`_etext`, `_sdata`, `__bss_start`, `__bss_stop`) and this code is fatal very early.

## `sources/bpf-next/arch/m68k/68000/ints.c`
- Purpose: generic interrupt-controller support for 68000/DragonBall systems plus trap/vector initialization.
- Important symbols: `process_int()` scans pending bits in `ISR` to derive IRQ numbers quickly; `intc_irq_mask/unmask()` manipulate `IMR`; `trap_init()` populates `_ramvec`; `init_IRQ()` sets `IVR = 0x40`, masks all interrupts, and installs `handle_level_irq`.
- Dependencies: CPU-specific register headers select `MC68EZ328`, `MC68VZ328`, or `MC68328`; low-level entry points are declared from assembly (`system_call`, `inthandler*`, `bad_interrupt`).
- Integration role: bridges hardware pending/mask registers to the generic Linux IRQ layer via `irq_chip` and `do_IRQ()`. Vector slots 65..71 map to distinct autovector handlers in `entry.S`.
- Risks/study notes: `process_int()` ignores its `vec` argument and resolves source solely from `ISR`; that matches the comment about EC000 limitations but is highly hardware-specific. `trap_init()` only explicitly initializes vectors 32 and 65..71; 72..255 default to `bad_interrupt`, leaving lower exception vectors to ROM/startup state.

## `sources/bpf-next/arch/m68k/68000/ints.h`
- Purpose: minimal shared declaration for the 68000 interrupt dispatcher.
- Important symbols: forward declaration of `struct pt_regs` and `asmlinkage void process_int(int vec, struct pt_regs *fp);`.
- Dependencies/integration: included by `ints.c`; the signature matches the assembly interrupt stubs in `entry.S`.
- Risks/study notes: tiny header, but the calling convention is ABI-sensitive because assembly pushes arguments manually.

## `sources/bpf-next/arch/m68k/68000/m68328.c`
- Purpose: board-support-package selector and default reset path for 68328/68EZ328/68VZ328-based non-MMU systems.
- Important symbols: `m68328_reset()` jumps through ROM vectors at `0x10c00000`; `config_BSP()` installs timer, RTC, and reset hooks, then dispatches to board-specific init (`init_ucsimm`, `init_dragen2`) based on config.
- Dependencies: `machdep` function pointers, RTC helper `m68328_hwclk`, timer init `hw_timer_init`, and optional boot logo headers gated by LCD/Pilot config.
- Integration role: central per-SoC glue beneath generic startup and above board-specific init files.
- Risks/study notes: reset base address differs from `dragen2_reset()`; that suggests board-specific ROM layout assumptions. `config_BSP()` can null out `mach_sched_init` for `CONFIG_PILOT && CONFIG_M68328`, so timer behavior is configuration-dependent.

## `sources/bpf-next/arch/m68k/68000/m68328.h`
- Purpose: local BSP interface header for 68000 DragonBall code.
- Important symbols: prototypes for `init_dragen2`, `init_ucsimm`, and `m68328_hwclk`.
- Dependencies/integration: included by `m68328.c`, `dragen2.c`, `timers.c`, and `ucsimm.c`.
- Risks/study notes: no include guards are shown in the excerpt, so normal usage depends on include discipline.

## `sources/bpf-next/arch/m68k/68000/romvec.S`
- Purpose: ROM-resident initial vector table for 68000 CPUs.
- Important symbols/config: `e_vectors` in `.romvec`; initial SP is `CONFIG_RAMBASE+CONFIG_RAMSIZE-4`, reset PC is `_start`, vector 2 is `buserr`, most exception slots point to `trap`, and TRAP #0 maps to `system_call`.
- Dependencies: depends on `_start`, `buserr`, `trap`, and `system_call` being provided elsewhere; uses build-time config for RAM top.
- Integration role: provides the earliest architectural entry/exception vectors before RAM vector setup in `trap_init()`.
- Risks/study notes: many vectors are zero-filled at the end, so behavior for those slots depends on hardware/ROM expectations. Initial SP calculation assumes RAM is contiguous and immediately usable at the configured top.

## `sources/bpf-next/arch/m68k/68000/screen.h`
- Purpose: embeds a 320x240 LCD framebuffer image used during board LCD initialization.
- Important symbols: `screen_width`, `screen_height`, and `static unsigned char screen_bits[]`; content is compiled only under `CONFIG_INIT_LCD`.
- Dependencies/integration: included by `dragen2.c`, which points `LSSA` at `screen_bits` for LCD startup.
- Risks/study notes: `static` gives each includer its own copy; that is acceptable only because the header appears intended for single inclusion in one C TU. Asset size is large and directly increases object size.

## `sources/bpf-next/arch/m68k/68000/timers.c`
- Purpose: generic hardware timer and low-resolution clocksource support for m68328-family non-MMU systems.
- Important symbols/config: compile-time timer source selection via `CLOCK_SOURCE`, `CLOCK_PRE`, and `TICKS_PER_JIFFY`; `hw_tick()` services Timer1 IRQ; `m68328_clk` is a 32-bit continuous clocksource; `m68328_hwclk()` exposes a minimal RTC read path.
- Dependencies: uses DragonBall VZ timer/RTC registers from `<asm/MC68VZ328.h>`, generic IRQ and clocksource APIs, and `mach_sched_init` hookup from `m68328.c`.
- Integration role: `hw_timer_init()` requests `TMR_IRQ_NUM`, programs compare/prescaler, enables Timer1, and registers the clocksource. This is the scheduler tick source for supported boards.
- Risks/study notes: `hw_tick()` resets `TSTAT` with `TSTAT &= 0`, which is unusual and only correct if the register is write-clear-like. Error handling logs failed `request_irq()` but still programs the timer. RTC support only fills hour/min/sec and hardcodes date fields.

## `sources/bpf-next/arch/m68k/68000/ucsimm.c`
- Purpose: uCsimm/uCdimm board init that imports bootloader-provided identity and command line data.
- Important symbols: `_bsc0/_bsc1` declarations for boot monitor calls `getserialnum`, `gethwaddr`, and `getbenv`; `init_ucsimm()` logs serial/MAC and copies `APPEND` into the kernel command buffer.
- Dependencies: boot monitor calling convention from `<asm/bootstd.h>`, string handling via `strscpy`, and machine hook dispatch from `m68328.c`.
- Integration role: board-specific command line population for `CONFIG_UCSIMM`/`CONFIG_UCDIMM`.
- Risks/study notes: has a file-local `errno` that exists only to satisfy old syscall-style stubs. `strscpy(p, command, size)` appears reversed if the intent is “copy boot env into command”; based strictly on visible code it copies the current kernel command buffer into the bootloader env string, which may be a bug or nonstandard API expectation.

## `sources/bpf-next/arch/m68k/Kbuild`
- Purpose: top-level arch object-directory selection for m68k subarchitectures.
- Important symbols/config: `obj-y += kernel/ mm/` always; per-platform directories are pulled in through `obj-$(CONFIG_...)`, including `68000/` for `CONFIG_M68000` and `coldfire/` for `CONFIG_COLDFIRE`.
- Dependencies/integration: consumed by Kbuild recursion; determines which platform trees are compiled into the architecture build.
- Risks/study notes: `CONFIG_SUN3X` includes both `sun3x/` and `sun3/`, so shared code assumptions matter. This file is purely build routing, not ordering-sensitive beyond normal Kbuild semantics.

## `sources/bpf-next/arch/m68k/Kconfig`
- Purpose: root architecture Kconfig for m68k CPU, MMU, platform, and generic capability selection.
- Important symbols/config: `config M68K` selects numerous generic kernel capabilities; `HZ` defaults to `1000` for `CLEOPATRA` else `100`; `MMU`, `MMU_MOTOROLA`, `MMU_COLDFIRE`, and `MMU_SUN3` define paging families; non-MMU builds expose `PM`.
- Dependencies: sources `Kconfig.cpu`, `Kconfig.machine`, `Kconfig.bus`, and `Kconfig.devices`.
- Integration role: drives compile-time selection seen throughout this subset, including non-MMU assumptions in `arch/m68k/68000/*`.
- Risks/study notes: many arch-wide `select`s affect ABI/build behavior indirectly (`ARCH_NO_PREEMPT`, `UACCESS_MEMCPY`, ELF relocation mode). Non-MMU vs MMU split is fundamental for entry code, toolchain flags, and available subsystems.

## `sources/bpf-next/arch/m68k/Kconfig.debug`
- Purpose: m68k-specific debug and early boot logging configuration.
- Important symbols/config: `BOOTPARAM`, `BOOTPARAM_STRING`, `EARLY_PRINTK`, and non-MMU-only options `FULLDEBUG`, `HIGHPROFILE`, `BDM_DISABLE`.
- Dependencies/integration: `EARLY_PRINTK` depends on `MMU_MOTOROLA`; these toggles influence build flags and boot-console behavior elsewhere.
- Risks/study notes: very small file, but `BOOTPARAM_STRING` injects built-in kernel command line data, which can materially change early boot behavior.

## `sources/bpf-next/arch/m68k/Makefile`
- Purpose: architecture-wide compiler, linker, image, and install rules for m68k builds.
- Important symbols/config: selects CPU-specific `-m68000`/`-m68040`/`-m68060` or ColdFire `-mcpu` flags; adds `-ffreestanding`; non-MMU builds define `UTS_SYSNAME="uClinux"` and `__uClinux__`; `KBUILD_LDFLAGS := -m m68kelf`.
- Dependencies: key off many `CONFIG_*` CPU/MMU options; image recipes produce `vmlinux.gz` and `vmlinux.bz2`, with optional stripping depending on `CONFIG_KGDB`.
- Integration role: central toolchain ABI surface for every file in this subset, especially assembly/C code that assumes a precise CPU ISA.
- Risks/study notes: the “minimum processor type” ordering is deliberate; misconfiguration can silently change instruction set availability. `CHECKFLAGS += -D__mc68000__` may influence sparse/static analysis assumptions.

## `sources/bpf-next/arch/m68k/amiga/Makefile`
- Purpose: build manifest for Amiga platform support objects.
- Important symbols/config: always builds `config.o amiints.o cia.o chipram.o amisound.o platform.o`; conditionally builds `pcmcia.o` with `CONFIG_AMIGA_PCMCIA`.
- Dependencies/integration: feeds Kbuild recursion under `arch/m68k/amiga/`.
- Risks/study notes: module split shows platform code is spread across IRQ, CIA, sound, memory, and device-registration layers.

## `sources/bpf-next/arch/m68k/amiga/amiga.h`
- Purpose: local Amiga platform header exposing sound hooks.
- Important symbols: `amiga_init_sound()` and `amiga_mksound()`.
- Dependencies/integration: consumed by `config.c` and `amisound.c`.
- Risks/study notes: narrow header; interface stability matters because `mach_beep` is wired to `amiga_mksound()`.

## `sources/bpf-next/arch/m68k/amiga/amiints.c`
- Purpose: Amiga custom-chip interrupt demultiplexing and controller setup.
- Important symbols: `amiga_irq_chip`, chained handlers `ami_int1/3/4/5`, and `amiga_init_IRQ()` which installs per-source IRQ controllers and CIA chained IRQs.
- Dependencies: uses Amiga custom registers (`amiga_custom`), IRQ numbering from `asm/amigaints.h`, PCMCIA/Gayle presence checks, and CIA init from `cia.c`.
- Integration role: translates shared custom interrupt request bits into Linux IRQs with `generic_handle_irq()`, while enabling the master interrupt bit and clearing pending state.
- Risks/study notes: per-level handlers read `intreqr & intenar`, acknowledge some sources directly, and intentionally leave serial receive ack to its driver. Shared/level behavior is hardware-specific, so ack sequencing is important.

## `sources/bpf-next/arch/m68k/amiga/amisound.c`
- Purpose: simple Amiga beep/sound generation using Paula audio DMA and a synthesized sine table.
- Important symbols: `sine_data[]`, exported `amiga_audio_min_period` and `amiga_audio_period`, `amiga_init_sound()`, `amiga_mksound()`, and timer callback `nosound()`.
- Dependencies: chip RAM allocator `amiga_chip_alloc_res()`, `amiga_colorclock`, Paula registers in `amiga_custom`, and optional framebuffer interaction via `amifb_video_off()`.
- Integration role: initialized from `config_amiga()` and used via `mach_beep` when input beep support is enabled.
- Risks/study notes: uses channel 2 unconditionally and manipulates DMA directly; other audio users must coordinate. `nosound(0)` is called with a mismatched pointer type in old-style fashion but is consistent with `DEFINE_TIMER` callback signature through implicit null pointer use.

## `sources/bpf-next/arch/m68k/amiga/chipram.c`
- Purpose: Chip RAM resource allocator for memory that must live in Amiga chip-accessible RAM.
- Important symbols: exported `amiga_chip_size`, `amiga_chip_alloc()`, `amiga_chip_alloc_res()`, `amiga_chip_free()`, and `amiga_chip_avail()`.
- Dependencies: hardware-presence check `AMIGAHW_PRESENT(CHIP_RAM)`, kernel resource management (`request_resource`, `allocate_resource`), and Zorro-II address translation macros.
- Integration role: initialized by `config_amiga()`; used by early drivers like `amisound.c` that need DMA-visible chip memory.
- Risks/study notes: `amiga_chip_alloc_res()` is explicitly documented as not safe for freeing when used before `kmalloc()` is functional, but `amiga_chip_free()` still exists for normal later users. Allocation granularity is page-sized, which can waste space for tiny buffers.

## `sources/bpf-next/arch/m68k/amiga/cia.c`
- Purpose: interrupt support for the two Amiga CIA chips and their sub-IRQs.
- Important symbols: `ciaa_base`, `ciab_base`, `cia_set_irq()`, `cia_able_irq()`, shared `cia_handler()`, `cia_irq_chip`, `auto_irq_chip`, and `cia_init_IRQ()`.
- Dependencies: CIA register layout, Amiga custom interrupt request bits, generic IRQ APIs, and IRQ numbering from `asm/amigaints.h`.
- Integration role: each CIA sits behind an autovector level; this code turns autovector IRQ2/6 into chains of CIA subinterrupts and exposes them as Linux IRQ lines.
- Risks/study notes: register accesses are serialized only by local IRQ disable inside the main handler, not by explicit spinlocks. Correct behavior depends on preserving cached `icr_mask`/`icr_data` shadow state alongside hardware ICR semantics.

## `sources/bpf-next/arch/m68k/amiga/config.c`
- Purpose: main Amiga platform detection, bootinfo parsing, machine-hook installation, timer setup, reset path, debug console support, and `/proc` hardware reporting.
- Important symbols: global exported hardware descriptors (`amiga_eclock`, `amiga_colorclock`, `amiga_chipset`, `amiga_hw_present`, etc.), `amiga_parse_bootinfo()`, `config_amiga()`, `amiga_sched_init()`, `amiga_reset()`, and early `debug=` handlers.
- Dependencies: extensive ties to bootinfo formats, Zorro autoconfig, platform hooks in `machdep`, CIA/chip RAM/sound subsystems, and clocksource/console APIs.
- Integration role: this is the central Amiga BSP; it enumerates hardware, sets resources, installs IRQ/timer/reset/beep hooks, initializes allocators, and optionally registers debugging consoles backed by chip RAM or serial.
- Risks/study notes: very broad file with many hardware-specific assumptions. The reset path contains distinct MMU teardown sequences for 040/060 vs 020/030. Several early debug modes steal chip RAM or directly touch serial/custom registers, so they materially alter boot-time state.

## `sources/bpf-next/arch/m68k/amiga/pcmcia.c`
- Purpose: low-level PCMCIA helper routines for Amiga Gayle-based systems.
- Important symbols: `pcmcia_reset()`, `pcmcia_copy_tuple()`, voltage/speed setters, and write-enable toggles; `cfg_byte` caches Gayle configuration bits.
- Dependencies: Gayle register definitions from `asm/amigayle.h` and PCMCIA constants from `asm/amipcmcia.h`.
- Integration role: exported helpers for higher-level PCMCIA/Card Services code or drivers that need tuple reads and socket control.
- Risks/study notes: tuple walking assumes attribute-memory layout with bytes on every other address. Reset is a busy-wait on `jiffies`. Comments note tuple reads may trigger write IRQ side effects.

## `sources/bpf-next/arch/m68k/amiga/platform.c`
- Purpose: registers platform devices/resources for Amiga buses and on-board peripherals.
- Important symbols: `amiga_init_bus()` publishes Zorro memory windows; `amiga_init_devices()` registers video, audio, floppy, SCSI, IDE, keyboard, mouse, serial, parallel, and RTC devices using `platform_device_register_simple()`.
- Dependencies: optional `CONFIG_ZORRO`, hardware-presence bits from `amiga_hw_present`, Zorro autoconfig inventory, and Gayle IDE platform data structs.
- Integration role: bridges low-level hardware detection in `config.c` to generic driver binding through platform devices.
- Risks/study notes: device presence sometimes depends on both built-in hardware flags and specific Zorro card detection. Error handling returns on first failed registration, so later devices may not appear if an earlier platform device creation fails.

## `sources/bpf-next/arch/m68k/apollo/Makefile`
- Purpose: build manifest for Apollo platform support.
- Important symbols/config: builds `config.o` and `dn_ints.o`.
- Dependencies/integration: Kbuild recursion under `arch/m68k/apollo/`.
- Risks/study notes: minimal split suggests most Apollo support is concentrated in configuration and IRQ setup.

## `sources/bpf-next/arch/m68k/apollo/apollo.h`
- Purpose: local Apollo platform header.
- Important symbols: prototype `dn_init_IRQ(void)`.
- Dependencies/integration: used by `config.c` and `dn_ints.c`.
- Risks/study notes: very small ABI surface.

## `sources/bpf-next/arch/m68k/apollo/config.c`
- Purpose: Apollo Domain platform configuration, model detection, timer IRQ service, RTC access, and reset/heartbeat hooks.
- Important symbols: global physical-address variables (`sio01_physaddr`, `rtc_physaddr`, etc.), `apollo_parse_bootinfo()`, `dn_setup_model()`, `config_apollo()`, `dn_sched_init()`, `dn_timer_int()`, `dn_dummy_hwclk()`, and `dn_dummy_reset()`.
- Dependencies: Apollo bootinfo tags, machine hooks, Apollo MMIO register mappings from `asm/apollohw.h`, and IRQ numbering.
- Integration role: selects model-specific peripheral base addresses, installs platform hooks, and zeroes the DMA translation table.
- Risks/study notes: several models are unsupported and call `panic()`. Reset is a dummy infinite loop after printing `"The end !"`. Timer/RTC code directly pokes raw register layouts with no abstraction or locking.

## `sources/bpf-next/arch/m68k/apollo/dn_ints.c`
- Purpose: Apollo IRQ controller implementation for 16 PIC-backed interrupts.
- Important symbols: `apollo_irq_startup()`, `apollo_irq_shutdown()`, `apollo_irq_eoi()`, `apollo_irq_chip`, and `dn_init_IRQ()`.
- Dependencies: PIC base addresses `pica`/`picb`, generic `m68k_setup_user_interrupt()` and `m68k_setup_irq_controller()`.
- Integration role: maps user vector block `VEC_USER + 96` to 16 Apollo IRQs handled as `handle_fasteoi_irq`.
- Risks/study notes: startup/shutdown directly clear/set PIC mask bits based on IRQ number split at 8. EOI writes both PICs unconditionally, which is simple but coarse.

## `sources/bpf-next/arch/m68k/atari/Makefile`
- Purpose: build manifest for Atari platform support.
- Important symbols/config: always builds config, time, debug, interrupt, ST-DMA, sound, and ST-RAM support; conditionally adds keyboard core and NVRAM support.
- Dependencies/integration: Kbuild recursion under `arch/m68k/atari/`.
- Risks/study notes: indicates broad platform surface, including dedicated debugging and allocator code.

## `sources/bpf-next/arch/m68k/atari/ataints.c`
- Purpose: Atari interrupt-controller setup for autovector, MFP, Timer D fan-out, and EtherNAT CPLD interrupts.
- Important symbols: `atari_irq_chip`, `atari_mfptimer_chip`, `atari_ethernat_chip`, `atari_init_IRQ()`, `atari_register_vme_int()`, and `atari_unregister_vme_int()`.
- Dependencies: Atari hardware presence checks, MFP/SCC/SCU/ST-DMA helpers, vector table access, and EtherNAT MMIO via `ioremap`.
- Integration role: central IRQ demux/controller install for Atari machines, including user interrupt vectors and special-case timer D and external adapter IRQs.
- Risks/study notes: EtherNAT CPLD register mapping is lazy and repeated in enable/disable/startup paths. VME vector allocator scans a bitmap but only checks `i == 16`, despite the bitmap/comment implying 32 possible entries; that limit deserves scrutiny.

## `sources/bpf-next/arch/m68k/atari/atakeyb.c`
- Purpose: Atari IKBD keyboard/mouse/joystick protocol handler and low-level command sender.
- Important symbols: IRQ hook pointers for MIDI/keyboard/mouse, `KEYBOARD_STATE`, `atari_keyboard_interrupt()`, `ikbd_write()`, many `ikbd_*` command helpers, and `atari_keyb_init()`.
- Dependencies: ACIA/MFP hardware, Atari keyboard/joystick headers, Linux input/keyboard infrastructure, and `request_irq()` on `IRQ_MFP_ACIA`.
- Integration role: parses multiplexed IKBD byte streams into keyboard/mouse/joystick events and exports device-control commands for other subsystems.
- Risks/study notes: overrun recovery is stateful and heuristic (`RESYNC`). Initialization busy-waits for self-test completion using `jiffies`. Many command helpers have no response validation. Hook-based integration means consumers must tolerate being called from IRQ context.

## `sources/bpf-next/arch/m68k/atari/atari.h`
- Purpose: local Atari platform header for cross-file hooks.
- Important symbols: prototypes for IRQ init, sound command/beep, scheduler init, and RTC accessors.
- Dependencies/integration: shared by Atari platform files.
- Risks/study notes: exposes only the platform entry points; implementation contracts remain implicit.

## `sources/bpf-next/arch/m68k/atari/atasound.c`
- Purpose: simple Atari beep and Microwire sound-control support.
- Important symbols: `atari_microwire_cmd()` and `atari_mksound()`; PSG constants `PSG_FREQ` and `PSG_ENV_FREQ_10`.
- Dependencies: TT Microwire registers, YM sound chip registers, and IRQ-safe register programming.
- Integration role: provides machine beep functionality via `mach_beep` and Microwire control for platform init.
- Risks/study notes: `atari_mksound()` directly reprograms PSG mixer and envelope state, so concurrent audio users must coordinate. Microwire command path busy-waits until hardware finishes sending.

## `sources/bpf-next/arch/m68k/atari/config.c`
- Purpose: main Atari platform detection, bootinfo parsing, machine-hook setup, reset path, hardware resource registration, and optional platform device creation.
- Important symbols: exported globals `atari_mch_cookie`, `atari_hw_present`, `atari_switches`; `atari_parse_bootinfo()`, `config_atari()`, `atari_reset()`, `atari_get_model()`, `atari_get_hardware_list()`, and `atari_platform_init()`.
- Dependencies: wide set of Atari hardware register blocks, RTC/sound/timer/IRQ helpers, ST-RAM allocator, and optional EtherNAT/EtherNEC/IDE/SCSI platform devices.
- Integration role: this is the central Atari BSP, analogous to `config_amiga()`.
- Risks/study notes: hardware detection uses many probe writes/reads and DTACK assumptions. Reset path relies on executing after MMU teardown and hardcoded physical fallback addresses for some machines. `switches=` early param directly changes ACIA and PSG pin state very early.

## `sources/bpf-next/arch/m68k/atari/debug.c`
- Purpose: Atari early/debug console support over MFP serial, SCC serial, MIDI, or parallel port.
- Important symbols: `atari_console_driver`, device-specific `*_console_write()` functions, initialization helpers `atari_init_mfp_port()`, `atari_init_scc_port()`, `atari_init_midi_port()`, and early-param parser `atari_debug_setup()`.
- Dependencies: raw Atari serial/parallel hardware blocks, `register_console()`, and `early_param("debug", ...)`.
- Integration role: lets early boot logging bypass normal TTY drivers and go straight to selected hardware.
- Risks/study notes: SCC init is timing-sensitive and uses hand-coded register programming plus coarse delays. Parallel console path can silently disable itself if the printer never responds. Early setup directly mutates hardware state used later by real drivers.

## `sources/bpf-next/arch/m68k/atari/nvram.c`
- Purpose: Atari CMOS/NVRAM access layer with checksum validation plus optional `/proc/driver/nvram` presentation.
- Important symbols: `atari_nvram_set_checksum()`, `atari_nvram_initialize()`, read/write/get_size helpers, checksum internals, and procfs formatter `atari_nvram_proc_read()`.
- Dependencies: RTC index/data port access via `CMOS_READ/WRITE`, shared `rtc_lock`, and Atari hardware gating (`TT_CLK` required for proc init).
- Integration role: exposes platform-specific nonvolatile settings storage and decodes several Falcon/TOS configuration bytes for proc output.
- Risks/study notes: all reads/writes fail with `-EIO` if checksum is bad, which is safe but unforgiving. Write path recomputes checksum after each call. The proc decoder is read-only and assumes byte-layout conventions embedded in comments/tables.

## `sources/bpf-next/arch/m68k/atari/stdma.c`
- Purpose: cooperative lock and shared IRQ dispatch for the Atari ST-DMA controller used by multiple devices.
- Important symbols: `stdma_try_lock()`, `stdma_lock()`, `stdma_release()`, `stdma_is_locked_by()`, `stdma_islocked()`, `stdma_init()`, and shared IRQ trampoline `stdma_int()`.
- Dependencies: wait queues, shared interrupt `IRQ_MFP_FDC`, and Atari IRQ registration.
- Integration role: serializes drivers sharing the ST-DMA hardware and forwards the shared interrupt to the current owner-supplied ISR.
- Risks/study notes: lock ownership is purely convention-based and tied to a single stored ISR pointer. `stdma_int()` ignores the return value of the delegated ISR and always returns `IRQ_HANDLED`. Clients must not call `stdma_lock()` from IRQ context.

## `sources/bpf-next/arch/m68k/atari/stram.c`
- Purpose: allocator for reserved Atari ST-RAM, guaranteeing allocations from DMA/legacy-compatible memory.
- Important symbols: `atari_stram_init()`, `atari_stram_reserve_pages()`, `atari_stram_map_pages()`, translation helpers `atari_stram_to_virt/phys`, and alloc/free APIs `atari_stram_alloc()` / `atari_stram_free()`.
- Dependencies: early memory inventory `m68k_memory[]`, memblock or `ioremap` depending on whether the kernel itself resides in ST-RAM, and kernel resource management.
- Integration role: reserves a configurable ST-RAM pool (`stram_pool`, default 1 MiB) during early boot and exposes later allocations to drivers.
- Risks/study notes: behavior differs sharply depending on `kernel_in_stram`. When the kernel is outside ST-RAM, the pool starts at physical page 1 to avoid supervisor-only low memory. Pool size is global and fixed via early param `stram_pool=`.

## `sources/bpf-next/arch/m68k/atari/time.c`
- Purpose: Atari scheduler clock, clocksource, and RTC support for MFP timer C, MSTE RTC, and TT RTC.
- Important symbols: exported `rtc_lock`, `atari_sched_init()`, clocksource `atari_clk`, IRQ handler `mfp_timer_c_handler()`, and RTC accessors `atari_mste_hwclk()` / `atari_tt_hwclk()`.
- Dependencies: MFP timer registers, RTC chip register conventions, BCD helpers, and machine hooks from `config_atari()`.
- Integration role: provides the periodic tick, monotonic clocksource, and platform `mach_hwclk` backends.
- Risks/study notes: clocksource relies on `last_timer_count` monotonic filtering and comments note pending-interrupt edge cases. TT RTC access uses polling around `RTC_UIP` and sets `RTC_SET` under local IRQ disable; incorrect timing here can corrupt RTC reads/writes.

## `sources/bpf-next/arch/m68k/bvme6000/Makefile`
- Purpose: build manifest for the BVME6000 platform.
- Important symbols/config: builds `config.o` and `rtc.o`.
- Dependencies/integration: simple Kbuild routing for that machine family.
- Risks/study notes: no source from this directory beyond the Makefile is visible here, so only the build composition is knowable from the prompt.
