## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/sh7723.h`
SoC description header for SH7723 pinmux and module IDs. The first enum assigns GPIO pin/function selectors for many multiplexed peripherals (SCIF, LCDC, CEU, SDHI, MSIOF, ATAPI, etc.); the second enum assigns `HWBLK_*` indices for clock/power gating. Integration is by numeric enum identity rather than logic here, so reordering is risky; study alongside the SH7723 PFC/clock code that consumes these IDs.

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/sh7724.h`
SH7724 variant of the SoC descriptor: large pin/function enum, `HWBLK_*` module list, `SHDMA_SLAVE_*` DMA request IDs, and extern declarations for three clocks. It ties pinctrl, DMA routing, and clock code together by shared numeric constants and symbol names; the main risk is silent mismatch if any consumer assumes a different enum order or alternate mux lane.

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/sh7734.h`
Pin-function catalog for SH7734, using `GPIO_GP_bank_bit` naming and large `GPIO_FN_*` multiplexing tables grouped by IPSR register. There is no executable logic, but the header effectively defines the SoC pinmux namespace; correctness depends on exact ordering and comment-to-hardware correspondence, especially where one pin exposes many alternate functions.

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/sh7757.h`
SH7757 pin/function and DMA slave ID definitions. The GPIO enum mixes plain port pins with muxed peripheral functions (LBSC, RMII, SPI, SCIF, IIC, eMMC, ONFI, LPC, APM), followed by `SHDMA_SLAVE_*` request identifiers; these are kernel-internal ABI points for board setup, DMA engine tables, and PFC code, so edits are high-risk even though the file has no behavior.

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/sh7785.h`
SH7785 pinmux header with boot mode documentation and a single enum covering GPIO pins plus a very large alternate-function namespace. It encodes overlap between local bus, PCI/DU signals, SCIF/SIOF/HAC/SSI, DMA, and NAND/flash pins; because multiplexing choices are packed into names like `GPIO_FN_D49_AD17_DB5`, study this with the datasheet before assuming one peripheral owns a pin.

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/sh7786.h`
SH7786 pinmux header plus one helper, `sh7786_mm_sel()`, which reads a memory-map selection register from `0xFC400020` via `__raw_readl()`. Unlike the purely declarative headers, this one depends on `<linux/io.h>` and exposes a live hardware query; callers implicitly trust that fixed address and the low 3-bit encoding.

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/shx3.h`
Compact pin/function namespace for SH-X3 parts: GPIO banks A-H, SCIF pins, local bus pins, DMAC signals, and interrupt lines. It is a minimal SoC descriptor used by pinctrl/board code; the risk is mostly enum-order coupling because there is no type separation between plain GPIOs and function selectors.

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/sigcontext.h`
Kernel-private SH-4 `struct sigcontext` layout for signal frames, containing GPRs, control registers, and FPU state. It mirrors the uapi definition and is layout-sensitive; any drift from user-visible `uapi/asm/sigcontext.h` would break signal delivery/restore compatibility.

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/sq.h`
Store-queue support header: alignment constants (`SQ_SIZE`, `SQ_ALIGN`), QACR register addresses, and prototypes for `sq_remap()`, `sq_unmap()`, and `sq_flush_range()`. It depends on address-space/page headers and documents the SH4 store-queue mapping model; misuse risks unaligned writes or wrong physical remaps into the P4 store-queue window.

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/watchdog.h`
Per-CPU-subtype watchdog register address definitions and common `WTCSR_*` bit masks. Compile-time `CONFIG_CPU_SUBTYPE_*` selects different MMIO layouts, so build configuration is part of the ABI here; a wrong subtype means writes hit the wrong registers.

## `sources/bpf-next/arch/sh/include/cpu-sh4a/cpu/dma.h`
Compile-time DMAC IRQ/base-address map for multiple SH4A subtypes, using `evt2irq()` from `<linux/sh_intc.h>`. It exports channel-completion and DMA-error IRQ constants plus one or two controller base addresses; the integration point is low-level DMA platform code, and the main risk is subtype-specific divergence hidden behind preprocessor branches.

## `sources/bpf-next/arch/sh/include/cpu-sh4a/cpu/serial.h`
Single extern declaration for `sh7722_sci_port_ops`, with a comment pinning it to `serial-sh7722.c`. This is a narrow linkage header between generic SCI code and SH7722-specific port ops; risk is low, but it is easy to miss because the only contract is symbol naming.

## `sources/bpf-next/arch/sh/include/mach-common/mach/highlander.h`
Board/FPGA register map for several Highlander-class boards selected by `CONFIG_SH_R7780MP`, `CONFIG_SH_R7780RP`, or `CONFIG_SH_R7785RP`. It defines FPGA MMIO addresses, board IRQ numbering (`HL_FPGA_IRQ_BASE`), and setup hooks like `highlander_plat_irq_setup()`; because the same header serves multiple boards with different maps, the config branch must match the actual platform exactly.

## `sources/bpf-next/arch/sh/include/mach-common/mach/hp6xx.h`
HP Jornada/Palmtop board constants: event-to-IRQ mappings, DAC channels, GPIO bit meanings, touch-screen scan constants, and a couple raw port addresses. It depends on `sh_intc`, `hd64461`, and raw I/O helpers; integration is board support and drivers toggling these bits, with risk around magic values and mixed legacy controllers.

## `sources/bpf-next/arch/sh/include/mach-common/mach/lboxre2.h`
L-BOX RE2 board IRQ definitions using `evt2irq()`, one board IRQ init prototype, and `__IO_PREFIX` setup for generic SH I/O helpers. The file is small but fixes the board’s interrupt numbering contract for CF, Ethernet, and PCI INTA/INTD lines.

## `sources/bpf-next/arch/sh/include/mach-common/mach/magicpanelr2.h`
Magic Panel R2 board register map plus convenience bit-set/clear macros over raw MMIO. It exposes BSC, USB/clock, INTC, and MTD-related addresses and aliases `PA_LED` to `PORT_PADR`; risks are typical of register-heavy headers: no type safety, read-modify-write races, and reliance on exact board wiring.

## `sources/bpf-next/arch/sh/include/mach-common/mach/mangle-port.h`
Endian-mangling policy for PCI/ISA I/O accesses when `CONFIG_SWAP_IO_SPACE` is enabled. The `ioswab*` and `__mem_ioswab*` macros distinguish preserving value vs. byte address during swapped accesses; integration is low-level port I/O, and misuse can produce subtle endian bugs in string/raw transfers.

## `sources/bpf-next/arch/sh/include/mach-common/mach/r2d.h`
RTS7751R2D board register/IRQ map, including FPGA control registers, board-reset ports, external device base addresses, and demux/setup prototypes. It defines a synthetic FPGA IRQ range (`R2D_FPGA_IRQ_BASE`) and names each line; study notes: board revisions share many addresses but differ in some control registers, so call sites must know which variant they run on.

## `sources/bpf-next/arch/sh/include/mach-common/mach/romimage.h`
Default non-assembler ROM-image hook: `mmcif_update_progress(int nr)` is an empty inline. This is a weak board-agnostic interface point used by boot-image code; boards override it with their own `mach/.../romimage.h`.

## `sources/bpf-next/arch/sh/include/mach-common/mach/sdk7780.h`
SDK7780 board memory map, FPGA register block, and two important IRQ identities (`IRQ_CFCARD`, `IRQ_ETHERNET`). It also sets `__IO_PREFIX` for board I/O helpers and declares `init_sdk7780_IRQ()`; the file is foundational for board drivers and assumes the board’s external-area layout from `addrspace.h`.

## `sources/bpf-next/arch/sh/include/mach-common/mach/secureedge5410.h`
SnapGear/SecureEdge 5410 I/O-port shim with cached shadow state. `SECUREEDGE_WRITE_IOPORT()` updates both hardware and `secureedge5410_ioport`, while `SECUREEDGE_READ_IOPORT()` merges unreadable write-only bits with readable status bits; integration is board LED/modem/RTC control, and concurrency/order bugs are possible because the cached port state is global.

## `sources/bpf-next/arch/sh/include/mach-common/mach/sh2007.h`
Board timing/programming constants for SH2007 external bus/PCMCIA areas, plus device base addresses for Ethernet, CF, IDE, and PC/104. The `CS5*CR_D` macros precompose register values from many timing fields, making the header a mini hardware configuration source; risk is high if any magic timing number is changed without electrical validation.

## `sources/bpf-next/arch/sh/include/mach-common/mach/sh7763rdp.h`
SH7763RDP board header with clock/pin-select/CPLD/USB register addresses and IRQ setup hooks. It uses `__IO_PREFIX` for generic port helpers; integration is board bring-up and IRQ demux, with very little abstraction over raw addresses.

## `sources/bpf-next/arch/sh/include/mach-common/mach/sh7785lcr.h`
SH7785LCR physical-memory-map description, documenting two alternate board layouts selected by DIP switch and naming NOR/PLD/I2C/SM107/USB/SD regions. This is mostly a board address contract; the key study note is that `CONFIG_SH_SH7785LCR_29BIT_PHYSMAPS` changes USB/SD placement materially.

## `sources/bpf-next/arch/sh/include/mach-common/mach/shmin.h`
Tiny header for SHMIN: one base I/O constant and network IRQ/base definitions. It depends on external IRQ naming (`IRQ2_IRQ`) not shown here, so portability relies on the wider SH board include stack.

## `sources/bpf-next/arch/sh/include/mach-common/mach/titan.h`
Titan board I/O prefix plus four `evt2irq()`-derived interrupt assignments for WAN/LAN/mPCI/USB. Note that `TITAN_IRQ_MPCIB` and `TITAN_IRQ_USB` share the same event code here, which is an immediate study point for demuxing or mutually exclusive hardware use.

## `sources/bpf-next/arch/sh/include/mach-common/mach/urquell.h`
Urquell board address-layout documentation and FPGA register-offset scheme via `BOARDREG()`/`UBOARDREG()`. It names many FPGA status/control registers and latch windows but no behavior; integration is board support code that treats the FPGA as the interrupt/control hub.

## `sources/bpf-next/arch/sh/include/mach-dreamcast/mach/dma.h`
Dreamcast DMA register definitions for G2 and PVR2, plus channel counts and cascade channel IDs. It is low-level hardware plumbing for the console’s bus DMA path; incorrect register programming here would affect graphics and expansion-device transfers directly.

## `sources/bpf-next/arch/sh/include/mach-dreamcast/mach/maple.h`
Maple bus constants for Dreamcast peripherals: DMA buffer sizing, bus registers, trigger modes, timeouts, and device function-code bits. This header is effectively the wire-level control namespace for controller/memcard/etc. discovery and DMA submission.

## `sources/bpf-next/arch/sh/include/mach-dreamcast/mach/pci.h`
GAPSPCI register-space and DMA-space definitions for Dreamcast expansion PCI, with `GAPSPCI_IRQ` tied to `HW_EVENT_EXTERNAL` from `sysasic.h` and an extern `gapspci_pci_ops`. Integration is the Dreamcast PCI host glue; all addresses are fixed platform MMIO constants.

## `sources/bpf-next/arch/sh/include/mach-dreamcast/mach/sysasic.h`
Dreamcast System ASIC event-to-virtual-IRQ definitions and IRQ init/demux prototypes. `HW_EVENT_IRQ_BASE` anchors the architecture’s synthetic IRQ range; drivers for Maple, GD-ROM, PVR2, AICA, and external devices depend on these event numbers being stable.

## `sources/bpf-next/arch/sh/include/mach-ecovec24/mach/romimage.h`
Board-specific ROM-image header for EcoVec24: assembler path includes a Partner-Jet setup script and cache-transition stub, while C path implements `mmcif_update_progress()` by disabling Hi-Z and lighting LEDs via `HIZCRA`/`PGDR`. It couples boot flow tightly to board wiring and raw MMIO.

## `sources/bpf-next/arch/sh/include/mach-kfr2r09/mach/kfr2r09.h`
KFR2R09 LCD hookup contract. When `CONFIG_FB_SH_MOBILE_LCDC` is enabled it exposes `kfr2r09_lcd_setup()`/`kfr2r09_lcd_start()` using `sh_mobile_lcdc_sys_bus_ops`; otherwise it provides stubs returning `-ENODEV` or no-op, so build config directly changes caller behavior.

## `sources/bpf-next/arch/sh/include/mach-kfr2r09/mach/romimage.h`
KFR2R09 ROM-image header: same assembler boot-script/cache-jump pattern as EcoVec, but the C-side `mmcif_update_progress()` remains empty. It is a board customization hook with no runtime logic unless included in boot-image assembly.

## `sources/bpf-next/arch/sh/include/mach-landisk/mach/gio.h`
LANDISK GIO userspace ABI header defining `/dev/giodrv` ioctl numbers, version, and read/write mode flags. This is stable external API surface: ioctl numbering and payload types (`unsigned char/short/long *`) are compatibility-sensitive.

## `sources/bpf-next/arch/sh/include/mach-landisk/mach/iodata_landisk.h`
LANDISK board MMIO and interrupt map for USB, ATA/FATA, LEDs, power, and PCI interrupts, plus `init_landisk_IRQ()`. It also installs board I/O helpers via `__IO_PREFIX`; study note: nearly every constant is a bare address or event code, so driver safety depends on centralizing access through board support.

## `sources/bpf-next/arch/sh/include/mach-migor/mach/migor.h`
Minimal MIGOR board header with a few port/BSC register addresses and one LCD setup prototype using `sh_mobile_lcdc_sys_bus_ops`. Integration is mostly LCD board code; the raw register defines imply board code may do direct mux/bus programming.

## `sources/bpf-next/arch/sh/include/mach-sdk7786/mach/fpga.h`
Comprehensive SDK7786 FPGA register map with bit definitions, exported base pointer/init hooks, and inline `fpga_read_reg()`/`fpga_write_reg()` helpers. It depends on `linux/io.h`, `bitops.h`, and a runtime-mapped `sdk7786_fpga_base`; this is the main internal ABI for board NMI, PCIe, power, I2C, and interrupt routing logic.

## `sources/bpf-next/arch/sh/include/mach-sdk7786/mach/irq.h`
Single prototype for `sdk7786_init_irq()`. It is a narrow board IRQ setup contract referenced by platform code.

## `sources/bpf-next/arch/sh/include/mach-se/mach/mrshpc.h`
Inline MR-SHPC PCMCIA window setup routine for SolutionEngine-class boards. `mrshpc_setup_windows()` probes card presence/voltage via CSR bits, programs common/attribute/I/O windows, and toggles I/O-window bytes directly; it depends on many `MRSHPC_*` and `PA_MRSHPC_MW2` addresses from board headers, and its magic values deserve datasheet cross-checking.

## `sources/bpf-next/arch/sh/include/mach-se/mach/se.h`
Generic SolutionEngine board map: ROM/SDRAM/external areas, DP83902A, super I/O, FPGA, MR-SHPC, optional SH Ether blocks, and IRQ definitions varying by CPU subtype. It is a broad platform contract used by board init, networking, PCMCIA, and interrupt setup; subtype-dependent address/IRQ branches are the main risk.

## `sources/bpf-next/arch/sh/include/mach-se/mach/se7206.h`
Very small SE7206 board header exposing SMSC/MRSHPC/LED addresses and `init_se7206_IRQ()`, plus I/O helper prefixing. It is a thin board-identity file rather than a full platform description.

## `sources/bpf-next/arch/sh/include/mach-se/mach/se7343.h`
SH-Mobile SolutionEngine 7343 board header with area map, MR-SHPC registers, many port-control/data registers, FPGA in/out registers, CPU IRQ events, and FPGA-local IRQ numbering. It also exposes `se7343_irq_domain`; integration spans pin muxing, PCMCIA, LCD, and board IRQ demux, so this header is central for SE7343 bring-up.

## `sources/bpf-next/arch/sh/include/mach-se/mach/se7721.h`
SE7721 board map for ROM/flash/SDRAM/peripheral/FPGA/MRSHPC, with one MRSHPC IRQ event and FPGA interrupt-level registers. It depends on `addrspace.h` and `sh_intc.h`; integration is board IRQ and PCMCIA setup.

## `sources/bpf-next/arch/sh/include/mach-se/mach/se7722.h`
SE7722 board header with area layout, MRSHPC/LED/FPGA/LAN addresses, selected GPIO mux registers, IRQ events, and FPGA-local interrupt numbering via `se7722_irq_domain`. It is the board-specific namespace for USB/SMC/MRSHPC interrupt routing and some direct port configuration.

## `sources/bpf-next/arch/sh/include/mach-se/mach/se7724.h`
SE7724 board constants: SH Ether MAC-address register locations, LED/IRQ control registers in FPGA space, CPU IRQ events, and a synthetic FPGA IRQ range split into three banks. Note the apparent typo-like reuse of `IRQ1_BASE` when defining `IRQ2_USB0/1`; that is a study risk worth checking in the corresponding IRQ code.

## `sources/bpf-next/arch/sh/include/mach-se/mach/se7751.h`
7751 SolutionEngine map covering ROM/SDRAM, DIP switches, LED, FPGA, MR-SHPC, and one network IRQ. It resembles `se.h` but is board-specific; callers rely on these fixed addresses for PCMCIA and interrupt-priority register programming.

## `sources/bpf-next/arch/sh/include/mach-se/mach/se7780.h`
SE7780 board map: flash/SDRAM/peripheral areas, LAN/LED/FPGA addresses, many FPGA interrupt-selection/status registers, and symbolic interrupt-pin positions. It is the main board contract for routing SMC91C111, SM501, IDE/iVDR, and external interrupts through the FPGA.

## `sources/bpf-next/arch/sh/include/mach-sh03/mach/io.h`
SH03 board I/O helper header with four IRL IRQ/priorities and `heartbeat_sh03()`. It contains no MMIO itself, just interrupt-priority constants and a board heartbeat hook.

## `sources/bpf-next/arch/sh/include/mach-sh03/mach/sh03.h`
SH03 PCI address map: PCI I/O and memory windows plus config-address/data ports. This is low-level board/host-bridge plumbing; the constants are fixed hardware windows.

## `sources/bpf-next/arch/sh/include/mach-x3proto/mach/hardware.h`
X3Proto board GPIO contract: `x3proto_gpio_setup()`, exported `x3proto_gpio_chip`, and `NR_BASEBOARD_GPIOS`. Integration is board GPIO registration, with the implementation explicitly living in `boards/mach-x3proto/gpio.c`.

## `sources/bpf-next/arch/sh/include/mach-x3proto/mach/ilsel.h`
Interrupt-level select API for X3Proto. `ilsel_source_t` names routeable sources and aliasing cases, while `ilsel_enable()`, `ilsel_enable_fixed()`, and `ilsel_disable()` provide the runtime control surface; the alias enum values show that IRQ-level tables are interleaved and nontrivial.

## `sources/bpf-next/arch/sh/include/uapi/asm/Kbuild`
UAPI install/generation metadata: `unistd_32.h` is generated, and `ucontext.h` is taken from generic asm. This file influences exported headers rather than runtime code.

## `sources/bpf-next/arch/sh/include/uapi/asm/auxvec.h`
SH ELF auxiliary-vector additions: `AT_FPUCW`, `AT_SYSINFO_EHDR`, and three cache-shape entries, with `AT_VECTOR_SIZE_ARCH` set to 5. The cache-shape bit encoding is documented inline; userland ABI depends on these numeric assignments staying fixed.

## `sources/bpf-next/arch/sh/include/uapi/asm/byteorder.h`
Selects little- or big-endian Linux byteorder helpers based on `__LITTLE_ENDIAN__`. Very small, but it is foundational for all userspace-visible SH endian handling.

## `sources/bpf-next/arch/sh/include/uapi/asm/cachectl.h`
Userspace cacheflush ABI constants: data-cache invalidation/writeback/purge and instruction-cache flush, plus convenience aliases `ICACHE`, `DCACHE`, `BCACHE`. These numbers are syscall ABI and must remain stable.

## `sources/bpf-next/arch/sh/include/uapi/asm/cpu-features.h`
Bitmask definitions for SH CPU capabilities exposed via `AT_HWCAP`. The comment explicitly ties it to `cpu_flags[]` in `arch/sh/kernel/setup.c`; changing or reordering flags requires synchronized kernel/userland reporting.

## `sources/bpf-next/arch/sh/include/uapi/asm/hw_breakpoint.h`
Intentional placeholder for an otherwise empty UAPI header. Its only role is to keep the file present for build/patch tooling compatibility.

## `sources/bpf-next/arch/sh/include/uapi/asm/ioctls.h`
SH-specific ioctl-number header for files, tty/serial, pty, RS485, ISO7816, and legacy serial structures. This is a large userspace ABI surface with many encoded type sizes; accidental changes break compatibility immediately.

## `sources/bpf-next/arch/sh/include/uapi/asm/posix_types.h`
Simple wrapper including `asm/posix_types_32.h`. It exists to present the SH arch-specific type set through the standard UAPI path.

## `sources/bpf-next/arch/sh/include/uapi/asm/posix_types_32.h`
Defines legacy SH 32-bit kernel scalar types like `__kernel_uid_t`, `__kernel_gid_t`, and old device/uid/gid forms, then includes `asm-generic/posix_types.h`. This is base userspace ABI for libc/kernel type layout.

## `sources/bpf-next/arch/sh/include/uapi/asm/ptrace.h`
Top-level SH ptrace UAPI: request numbers for GPR/FPU/DSP/FDPIC access, a few user-struct offsets, and inclusion of `ptrace_32.h`. The numeric request IDs are ABI; the FDPIC extensions are SH-specific and tie user debuggers to arch behavior.

## `sources/bpf-next/arch/sh/include/uapi/asm/ptrace_32.h`
Defines register-number conventions, `struct pt_regs`, and `struct pt_dspregs` layout for 32-bit SH. This is critical debugger/signal ABI, and offsets/order must match low-level entry code and ptrace implementation exactly.

## `sources/bpf-next/arch/sh/include/uapi/asm/sigcontext.h`
Userspace-visible SH `struct sigcontext` matching the kernel-private version: GPRs, control registers, and FPU state. Signal-frame compatibility depends on this exact layout.

## `sources/bpf-next/arch/sh/include/uapi/asm/signal.h`
Adds SH-specific `SA_RESTORER` and, for userspace, defines legacy `struct old_sigaction` before including generic signal definitions. This file is part of the stable signal ABI.

## `sources/bpf-next/arch/sh/include/uapi/asm/sockios.h`
Socket-level ioctl constants for owner/process-group control and old timestamp retrieval using old timeval/timespec layouts. The `_OLD` names signal compatibility baggage; these values must stay aligned with networking UAPI expectations.

## `sources/bpf-next/arch/sh/include/uapi/asm/stat.h`
SH `stat`/`stat64` UAPI layouts, including `__old_kernel_stat` and the padded `stat64` shape compatible with old glibc. This is heavily ABI-constrained; the `STAT64_HAS_BROKEN_ST_INO` marker is a clue that historical compatibility drove the odd padding.

## `sources/bpf-next/arch/sh/include/uapi/asm/swab.h`
Optimized byte-swap primitives using SH assembly (`swap.b`, `swap.w`) for 16/32-bit and a composed 64-bit helper. It overrides generic swab hooks via `#define __arch_swab*`; correctness depends on the SH instruction semantics and endian-neutral inline assembly behavior.

## `sources/bpf-next/arch/sh/include/uapi/asm/unistd.h`
Thin wrapper including generated `unistd_32.h`. The syscall-number ABI lives in the generated file, not here.

## `sources/bpf-next/arch/sh/kernel/Makefile`
Top-level SH kernel-object build list. It selects core arch objects, conditionally adds subsystems like vsyscall/SMP/modules/kexec/ftrace/perf/dma-coherent/hw_breakpoint, and always builds `vmlinux.lds`; study it to understand which source files are architecture core versus config-gated.

## `sources/bpf-next/arch/sh/kernel/asm-offsets.c`
Kbuild helper program emitting assembly-visible offsets/sizes for `thread_info`, hibernation `pbe`/`swsusp_arch_regs`, and SH sleep-state structures. It depends on `DEFINE()` macros from `<linux/kbuild.h>` and is part of the ABI between C structs and assembly entry/suspend code.

## `sources/bpf-next/arch/sh/kernel/cpu/Makefile`
CPU-backend build map: picks SH2/SH2A/SH3/SH4 subdirs, adds SH4A and SH-Mobile family extras, and always builds common CPU support objects (`irq/`, `init.o`, `clock.o`, `fpu.o`, `pfc.o`, `proc.o`). This file shows the architecture layering between generic CPU code and family-specific backends.

## `sources/bpf-next/arch/sh/kernel/cpu/adc.c`
Implements `adc_single(channel)` for the on-chip ADC and exports it. It programs `ADCSR`, polls `ADCSR_ADF`, clears status/start bits, and returns a 10-bit sample from `ADDRAH/ADDRAL`; risks are busy-waiting forever if hardware never completes and returning `-1` only for channels `>= 8`.

## `sources/bpf-next/arch/sh/kernel/cpu/clock-cpg.c`
Legacy CPG clock bootstrap for simple SH platforms. It defines four root clocks (`master`, `peripheral`, `bus`, `cpu`), registers them via `arch_init_clk_ops()`, installs lookup aliases, and defaults `arch_clk_init()` to this path unless a CPU backend overrides it; ordering of `onchip_clocks[]` is explicitly significant.

## `sources/bpf-next/arch/sh/kernel/cpu/clock.c`
Top-level arch clock init sequence. It conditionally runs `arch_clk_init()`, then machine-vector clock init (`sh_mv.mv_clk_init`), then recalculates/enables clocks in the legacy non-`COMMON_CLK` path; failures are logged and propagated, so this is the central integration point between CPU and board clock setup.

## `sources/bpf-next/arch/sh/kernel/cpu/fpu.c`
Generic task-level FPU state lifecycle: lazy allocation/initialization in `init_fpu()`, and trap-driven restore in `fpu_state_restore()`. It depends on `task_xstate_cachep`, `boot_cpu_data.flags`, trap helpers, and current-thread metadata; the critical risk is enabling IRQs during first-use allocation and killing the task on allocation failure.

## `sources/bpf-next/arch/sh/kernel/cpu/init.c`
Core per-CPU bring-up: command-line `nofpu`/`nodsp`, speculative-execution and exception-mask register init, cache purge/re-enable logic, cache-shape detection, FPU/DSP probing/disable, ASID initialization, physical-address-width detection, BIOS VBR capture, trap setup, and xstate init. This is the main architectural bootstrap path, and it is highly hardware-sensitive: cache-init ordering, raw register constants, and CPU feature flags all matter.

## `sources/bpf-next/arch/sh/kernel/cpu/irq/Makefile`
Build selection for CPU IRQ backends: always `imask.o`, optionally `ipr.o` when `CONFIG_CPU_HAS_IPR_IRQ`. It encodes the two low-level interrupt-controller models supported by this subset.

## `sources/bpf-next/arch/sh/kernel/cpu/irq/imask.c`
Implements an interrupt controller abstraction using the SR.IMASK priority field only. `make_imask_irq()` installs `imask_irq_chip`; mask/unmask operations update a bitmap of enabled IRQ levels and rewrite SR via inline asm, with a documented limitation that level 15 will not work.

## `sources/bpf-next/arch/sh/kernel/cpu/irq/ipr.c`
Implements IPR-based IRQ masking/unmasking and controller registration. `register_ipr_controller()` allocates descriptors, binds `handle_level_irq`, and clears priority bits in the right IPR register/shift; integration depends on `struct ipr_desc/ipr_data` tables being correct, since bad offsets or shifts directly corrupt priority registers.

## `sources/bpf-next/arch/sh/kernel/cpu/pfc.c`
Minimal PFC registration glue. `sh_pfc_register()` populates one static `platform_device` with a name and resource table and registers it, so family-specific pinmux files only need to supply MMIO resources and a device name.

## `sources/bpf-next/arch/sh/kernel/cpu/proc.c`
CPU information reporting for `/proc/cpuinfo`, plus `get_cpu_subtype()`. It maps `CPU_*` enums to strings, renders CPU flags in sync with `asm/cpu-features.h`, prints cache geometry and physical address size, and exposes `cpuinfo_op`; risk is drift between enum/flag tables and actual CPU descriptors.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2/Makefile`
SH-2 backend build rules: core objects `ex.o`, `probe.o`, `entry.o`; SH7619-specific setup/clock support; and J2 SMP support when `CONFIG_SMP`. This is the family split point for SH-2-specific exception/clock/probe code.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2/clock-sh7619.c`
SH7619 clock-ops implementation. It derives master/module/bus/cpu clock rates from `FREQCR` and mode pins, installs four `sh_clk_ops` tables via `arch_init_clk_ops()`, and hard-fails with `BUG_ON(!pll2_mult)` if mode-pin decoding did not yield a supported multiplier.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2/entry.S`
SH-2 exception/interrupt/syscall entry path. It detects user vs. kernel origin, switches to the kernel stack if needed, builds a register frame manually, dispatches exceptions/IRQs/traps, and restores context in `restore_all`; dependencies include generated offsets, `entry-common.S`, per-CPU mode/current-thread globals, and optional BIOS/SMP hooks. This is critical ABI code: frame layout must match `pt_regs`, ptrace, and signal logic exactly.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2/ex.S`
Builds the SH-2 exception vector table and trampoline. Every hardware vector branches through a tiny stub that pushes `r1`, loads the exception number, and jumps to `exception_handler`; `vbr_base` is then a 256-entry table of those stub addresses.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2/probe.c`
SH-2 CPU probing. It fills `boot_cpu_data` for SH7619, optionally scans DT for J2 cache/MMIO state, enables J2 cache control, marks `CPU_HAS_CAS_L` for J2, and otherwise declares SH-2 combined-cache behavior by copying dcache into icache. Integration is with `cpu_init()`; incorrect cache geometry here cascades into cache flush/init bugs.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2/setup-sh7619.c`
Board/platform setup for SH7619: INTC vector/priority tables, platform devices for three SCIF ports, Ethernet, and CMT, plus early-device registration and clock ungating (`STBCR3`). This file is the concrete bridge from SoC interrupt/device resources to Linux platform devices.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2/smp-j2.c`
J2 SMP implementation driven by device tree. It wires up per-CPU IPI message bits, maps cpuid/IPI-trigger MMIO, requests a per-CPU IPI IRQ, starts secondary CPUs via `cpu-release-addr`, and registers `plat_smp_ops` with `CPU_METHOD_OF_DECLARE`; races are managed with `cmpxchg`, but correctness depends on DT resources and the bit-28 IPI trigger convention.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/Makefile`
SH-2A backend build map: common exception/entry/probe code, optional FPU emulation support, per-subtype setup/clock files, and GPIOLIB-gated pinmux registration objects. It shows that SH-2A support is more fragmented by subtype than plain SH-2.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7201.c`
Clock-rate derivation for SH7201. It uses `FREQCR` plus mode-pin-derived `pll2_mult` to define master/module/bus/cpu recalc ops; unlike generic CPG init, this backend fully overrides `arch_init_clk_ops()` for the subtype.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7203.c`
Clock backend for SH7203/SH7263. Master rate is PLL1×PLL2 over the parent; module and bus clocks divide off `FREQCR`, with bus using `pfc_divisors[idx-2]`, so valid register encodings matter. Study note: the divisor indexing assumes only supported `FREQCR` values occur.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7206.c`
Clock backend for SH7206/MX-G-style dividers. It computes master/bus/cpu/module rates from `FREQCR` and a mode-pin-decoded `pll2_mult`; unsupported pin combinations leave `pll2_mult` unset, so correctness relies on board strap validity.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7264.c`
More modern clock tree for SH7264, defining fixed root clocks (`r_clk`, `extal_clk`), a PLL clock, DIV4-derived CPU/peripheral clocks, and MSTP-gated module clocks with clkdev lookups. `arch_clk_init()` registers all of them, deriving `pll1_div` from mode pins; this is a full platform clock topology rather than simple per-class recalc ops.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7269.c`
SH7269 clock tree with fixed `PLL_RATE`, two peripheral branches, DIV4 CPU/bus clocks, and MSTP gates for CMT/USB/SCIF/MTU2/ADC/RTC. It is similar in structure to SH7264 but with a simpler fixed PLL model and two separate peripheral domains.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/entry.S`
SH-2A exception entry/restore path. It resembles SH-2 but uses SH-2A-specific bit instructions (`bld.b`, `bst.b`, `movmu.l`, `movml.l`) and a simpler single-CPU `__cpu_mode`/`__current_thread_info` model; frame layout and dispatch still feed common syscall/IRQ code through `entry-common.S`.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/ex.S`
SH-2A vector table generator supporting 512 exception numbers in two 256-entry banks. Two trampoline families map low and high exception numbers into `exception_handler`, reflecting the expanded SH-2A exception space.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/fpu.c`
SH-2A hard-FPU save/restore plus denormal-operation handling. `save_fpu()`/`restore_fpu()` move register banks explicitly, while `ieee_fpe_handler()` emulates selected denormal cases for `fcnvsd`, `fmul`, `fadd`, and `fsub` using software helpers; this is delicate correctness code with many numeric corner cases and comments noting missing guard-bit precision.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/opcode_helper.c`
Determines whether an SH opcode is 16 or 32 bits by inspecting the first 16-bit word. `instruction_size()` special-cases `movi20`, `movi20s`, 32-bit `mov/fmov/movu`, and bit operations; trap/decoder code can use this to advance PC correctly over mixed-width instructions.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/pinmux-sh7203.c`
Registers the SH7203 PFC as a platform device with one MMIO resource range. It is pure integration glue from subtype support to the generic `sh_pfc_register()` helper.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/pinmux-sh7264.c`
Same pattern as SH7203 pinmux registration, but for `pfc-sh7264` and a slightly different resource range. There is no logic beyond platform-device registration.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/pinmux-sh7269.c`
Registers `pfc-sh7269` with its MMIO window. This is another thin adapter to the shared SH PFC registration path.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/probe.c`
SH-2A CPU probing and cache descriptor setup. It marks all SH-2A CPUs as `CPU_HAS_OP32`, sets subtype-specific FPU/DSP flags, and programs a uniform 4-way 128-set L1 cache geometry copied to icache; this feeds later cache/FPU init in generic CPU code.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-mxg.c`
Platform setup for Renesas MX-G: interrupt vectors/groups/priorities/masks, SCI and MTU2 platform devices, and early-device registration. It is structurally similar to other subtype setup files and is the concrete resource map Linux uses for this SoC.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7201.c`
SH7201 platform resource/interrupt setup. It declares a large INTC table, exposes eight SCIFs plus RTC and MTU2 as platform devices, and ungates MTU2 clock in `plat_early_device_setup()` by clearing a bit in `STBCR3`; this file is the authoritative Linux view of SH7201 on-chip device resources.

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7203.c`
Shared setup for SH7203 and SH7263: INTC definitions, SCI/CMT/MTU2/RTC platform devices, and early clock ungating through `STBCR3`/`STBCR4`. The vector/priority tables include `#ifdef CONFIG_CPU_SUBTYPE_SH7263` differences for ROMDEC/SDHI/SRC/IEBI, so build configuration materially changes the interrupt map.
