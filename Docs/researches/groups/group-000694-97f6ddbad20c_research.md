## `sources/bpf-next/arch/arm/include/debug/imx-uart.h`
Purpose: SoC/port selection table for i.MX early debug UARTs. Important symbols/config: per-SoC `IMX*_UART{n}_BASE_ADDR`, token-pasting helpers like `IMX6UL_UART_BASE(n)`, and final `UART_PADDR` chosen by `CONFIG_DEBUG_IMX*_UART` plus `CONFIG_DEBUG_IMX_UART_PORT`. Dependencies/integration: consumed by low-level debug assembly such as `imx.S` before full serial driver init. Risks/study: entirely macro-driven, so invalid port/Kconfig combinations fail at preprocess time or leave `UART_PADDR` undefined; address correctness is ABI-critical for early boot logging.

## `sources/bpf-next/arch/arm/include/debug/imx.S`
Purpose: i.MX low-level debug UART macros for the generic ARM debug path. Important symbols/config: `IMX_IO_P2V()` mirrors platform VA mapping logic, `UART_VADDR`, and macros `addruart`, `senduart`, `busyuart`; `waituartcts`/`waituarttxrdy` are empty. Dependencies/integration: includes `<asm/assembler.h>` and `imx-uart.h`, and is pulled in via `CONFIG_DEBUG_LL_INCLUDE` by `arch/arm/kernel/debug.S`. Risks/study: comment explicitly notes duplication with `hardware.h`; if VA mapping drifts, debug output breaks even though the real driver may still work.

## `sources/bpf-next/arch/arm/include/debug/meson.S`
Purpose: Amlogic Meson AO UART early debug backend. Important symbols/config: AO UART offsets/status bits, `CONFIG_DEBUG_UART_PHYS`, `CONFIG_DEBUG_UART_VIRT`, and polling macros for FIFO-full/empty states. Dependencies/integration: provides the standard `addruart`/`senduart`/`busyuart` contract expected by `debug.S`. Risks/study: assumes the configured virtual/physical addresses are already valid; only minimal flow-control handling exists.

## `sources/bpf-next/arch/arm/include/debug/msm.S`
Purpose: Qualcomm MSM UARTDM early debug implementation. Important symbols/config: `CONFIG_DEBUG_UART_PHYS/VIRT`, write to `UARTDM_TF` at `0x70`, readiness handling through status/interrupt registers, explicit TX-ready clearing and NCF update. Dependencies/integration: plugs into generic debug code; uses `ARM_BE8(rev ...)` for endian-safe register accesses. Risks/study: sequencing is more stateful than simple 8250-style UARTs, so register layout mismatches would silently hang early printk.

## `sources/bpf-next/arch/arm/include/debug/omap2plus.S`
Purpose: OMAP/Zoom low-level debug helper with runtime-configured UART base. Important symbols/config: `omap_uart_phys/virt/lsr` state in `.data`, `ZOOM_UART_*`, `UART_OFFSET`, and macros that cache discovered UART addresses/LSR offsets. Dependencies/integration: uses `<linux/serial_reg.h>` and feeds standard debug macros. Risks/study: self-relocating address math is subtle; the macro mutates persistent state, so early initialization order matters.

## `sources/bpf-next/arch/arm/include/debug/palmchip.S`
Purpose: Palmchip-specific 8250-style debug shim. Important symbols/config: redefines `UART_TX`, `UART_LSR`, `UART_MSR` register indices, then includes `<debug/8250.S>`. Dependencies/integration: relies almost entirely on the generic 8250 debug implementation. Risks/study: correctness hinges on these alternate register numbers matching the Palmchip block.

## `sources/bpf-next/arch/arm/include/debug/pl01x.S`
Purpose: ARM PrimeCell PL01x UART early debug macros. Important symbols/config: optional `addruart` when `CONFIG_DEBUG_UART_PHYS` is set, byte write to `UART01x_DR`, polling `UART01x_FR_TXFF` and `UART01x_FR_BUSY`. Dependencies/integration: uses `<linux/amba/serial.h>`; also reused indirectly by SoC wrappers like `ux500.S` and `vexpress.S`. Risks/study: expects proper MMIO mapping from Kconfig or wrapper headers; missing `addruart` is intentional for wrappers that define it themselves.

## `sources/bpf-next/arch/arm/include/debug/renesas-scif.S`
Purpose: Renesas SCIF/SCIFA early debug backend. Important symbols/config: `SCIF_PHYS`, derived `SCIF_VIRT`, conditional register offsets `FTDR`/`FSR` based on SoC or physical base, and `TDFE`/`TEND` polling bits. Dependencies/integration: standard debug macro provider for generic ARM debug output. Risks/study: compile-time offset selection from `CONFIG_DEBUG_UART_PHYS` is brittle if a new SCIF variant shares ranges but not layout.

## `sources/bpf-next/arch/arm/include/debug/s3c24xx.S`
Purpose: Samsung S3C24xx wrapper around shared Samsung UART debug logic. Important symbols/config: `addruart`, SoC-specific FIFO helpers `fifo_full_s3c2410` and `fifo_level_s3c2410`, then inclusion of `<debug/samsung.S>`. Dependencies/integration: depends on `<linux/serial_s3c.h>` definitions and the shared Samsung macro body. Risks/study: behavior is split across this file and `samsung.S`; study both together.

## `sources/bpf-next/arch/arm/include/debug/s5pv210.S`
Purpose: Samsung S5PV210 early debug wrapper selecting a UART instance and then delegating to shared Samsung logic. Important symbols/config: `S3C_VA_UART`, `S5PV210_PA_UART`, `CONFIG_DEBUG_S3C_UART`, aliasing `fifo_full`/`fifo_level` to S5PV210-specific helpers. Dependencies/integration: includes `<debug/samsung.S>`. Risks/study: virtual address alignment is constrained by early section mappings; comments call that out explicitly.

## `sources/bpf-next/arch/arm/include/debug/sa1100.S`
Purpose: SA1100 early debug UART macros with runtime probing of active serial port. Important symbols/config: `UTCR3`, `UTDR`, `UTSR1` bits, MMU-aware base selection, and `addruart` logic that probes Ser3/Ser1/Ser2 by checking `UTCR3_TXE`. Dependencies/integration: feeds generic `debug.S` without any external include. Risks/study: port autodetection is unusual; probe side effects and assumptions must match boot ROM/board setup.

## `sources/bpf-next/arch/arm/include/debug/samsung.S`
Purpose: Shared Samsung UART debug macro implementation. Important symbols/config: FIFO helpers for S5PV210 and S3C2440, overridable `fifo_level`/`fifo_full`, `senduart`, and FIFO/non-FIFO polling paths in `busyuart`/`waituarttxrdy`. Dependencies/integration: included by SoC wrappers such as `s3c24xx.S` and `s5pv210.S`. Risks/study: wrapper files can override helper macro names, so behavior is partly late-bound at preprocess time.

## `sources/bpf-next/arch/arm/include/debug/sti.S`
Purpose: STMicroelectronics ASC early debug backend. Important symbols/config: TX/status offsets, `ASC_STA_TX_FULL/EMPTY`, and straightforward polling/write macros based on `CONFIG_DEBUG_UART_PHYS/VIRT`. Dependencies/integration: standard low-level debug include. Risks/study: no endian fixups or flow control; correctness depends on native register layout matching byte/word accesses used here.

## `sources/bpf-next/arch/arm/include/debug/stm32.S`
Purpose: STM32 USART early debug backend covering several STM32 families. Important symbols/config: offset selection by `CONFIG_STM32*DEBUG_UART`, status bits `STM32_USART_TC/TXE`, and generic `addruart`/poll/send macros. Dependencies/integration: standard backend for `debug.S`. Risks/study: register offsets differ across families; the compile-time split is the key thing to verify when studying board configs.

## `sources/bpf-next/arch/arm/include/debug/tegra.S`
Purpose: NVIDIA Tegra early debug backend with dynamic UART selection/probing. Important symbols/config: many physical bases, `checkuart` helper, `UART_VIRTUAL_BASE`, optional ODMDATA-based auto-selection, and persistent `tegra_uart_config` state shared between decompressor/kernel builds. Dependencies/integration: mixes early hardware probing with generic 8250-like send/wait macros. Risks/study: this is one of the most stateful debug backends; it relies on reset/clock registers, writable storage in early text for zImage, and validity checks to avoid touching unusable UARTs.

## `sources/bpf-next/arch/arm/include/debug/uncompress.h`
Purpose: tiny decompressor-side debug API shim. Important symbols/config: `putc()` exists only under `CONFIG_DEBUG_UNCOMPRESS`; `flush()` and `arch_decomp_setup()` are empty inline hooks. Dependencies/integration: lets decompressor code compile regardless of debug enablement. Risks/study: intentionally minimal; real output path lives elsewhere.

## `sources/bpf-next/arch/arm/include/debug/ux500.S`
Purpose: Ux500 debug wrapper selecting a PL01x-compatible UART. Important symbols/config: `CONFIG_UX500_DEBUG_UART`, `CONFIG_UX500_SOC_DB8500`, physical base macros, fixed `UART_VIRT_BASE`, and inclusion of `<debug/pl01x.S>`. Dependencies/integration: provides `addruart`, then reuses the PL01x send/wait logic. Risks/study: explicitly rejects multi-SoC builds; build warnings/errors are the main guardrail.

## `sources/bpf-next/arch/arm/include/debug/vexpress.S`
Purpose: Versatile Express debug wrapper with optional runtime UART0 map detection. Important symbols/config: original vs RS1 physical offsets, `CONFIG_DEBUG_VEXPRESS_UART0_DETECT`, CPU ID check in `addruart`, and reuse of `<debug/pl01x.S>`. Dependencies/integration: wrapper around PL01x for board-family-specific address selection. Risks/study: CPU-ID-based memory-map guess is heuristic, not a generic bus discovery mechanism.

## `sources/bpf-next/arch/arm/include/debug/vf.S`
Purpose: Vybrid/Freescale UART early debug backend. Important symbols/config: `VF_UART*_BASE_ADDR`, port selection via `CONFIG_DEBUG_VF_UART_PORT`, derived virtual base inside a 16MB section, and simple send/busy macros. Dependencies/integration: standard low-level debug include. Risks/study: `waituarttxrdy` is empty, so only final transmit-complete polling is used.

## `sources/bpf-next/arch/arm/include/debug/vt8500.S`
Purpose: VT8500 UART0 early debug backend. Important symbols/config: fixed phys/virt/offset constants, only compiled for `CONFIG_DEBUG_VT8500_UART0`, with byte send and status polling at offset `0x1c`. Dependencies/integration: standard debug macro provider. Risks/study: narrow scope; no multi-UART abstraction.

## `sources/bpf-next/arch/arm/include/debug/zynq.S`
Purpose: Zynq PS UART early debug backend. Important symbols/config: status/FIFO offsets, `UART0/1_PHYS/VIRT`, `IS_ENABLED(CONFIG_DEBUG_ZYNQ_UART1)` selection, and TX-empty/full polling. Dependencies/integration: standard include for `debug.S`, with endian correction on status reads. Risks/study: `waituarttxrdy` waits for `TXEMPTY`, while `busyuart` waits for FIFO not-full; naming differs from some backends, so compare call sites carefully.

## `sources/bpf-next/arch/arm/include/uapi/asm/Kbuild`
Purpose: UAPI export/build instructions for ARM asm headers. Important symbols/config: generates `unistd-oabi.h` and `unistd-eabi.h`, exports generic `kvm_para.h`. Dependencies/integration: consumed by Kbuild/UAPI header generation, not runtime code. Risks/study: changes here alter installed userspace headers and syscall ABI artifacts.

## `sources/bpf-next/arch/arm/include/uapi/asm/auxvec.h`
Purpose: ARM UAPI auxvec definitions. Important symbols/config: `AT_SYSINFO_EHDR` set to `33` for VDSO location. Dependencies/integration: visible to libc/userspace ELF startup code. Risks/study: ABI header, so numeric stability matters.

## `sources/bpf-next/arch/arm/include/uapi/asm/byteorder.h`
Purpose: ARM UAPI endian-selection wrapper. Important symbols/config: switches on `__ARMEB__` to include big- or little-endian generic byteorder helpers. Dependencies/integration: foundational userspace/kernel-header include. Risks/study: pure ABI/include plumbing; little logic beyond architecture-endian dispatch.

## `sources/bpf-next/arch/arm/include/uapi/asm/fcntl.h`
Purpose: ARM-specific UAPI open flag additions before falling back to generic `fcntl`. Important symbols/config: `O_DIRECTORY`, `O_NOFOLLOW`, `O_DIRECT`, `O_LARGEFILE`. Dependencies/integration: included by userspace and compat layers expecting ARM-specific constants. Risks/study: numeric values are ABI.

## `sources/bpf-next/arch/arm/include/uapi/asm/hwcap.h`
Purpose: UAPI exposure of ARM `AT_HWCAP`/`AT_HWCAP2` feature bits. Important symbols/config: many `HWCAP_*` and `HWCAP2_*` flags, plus composed `HWCAP_IDIV`. Dependencies/integration: used by loader/libc/runtime feature dispatch and by kernel ELF code. Risks/study: feature bit meaning is stable ABI even if internal detection evolves.

## `sources/bpf-next/arch/arm/include/uapi/asm/ioctls.h`
Purpose: ARM UAPI ioctl additions. Important symbols/config: defines `FIOQSIZE`, then includes generic ioctl set. Dependencies/integration: exported to userspace. Risks/study: tiny ABI header.

## `sources/bpf-next/arch/arm/include/uapi/asm/mman.h`
Purpose: ARM UAPI mmap policy hook. Important symbols/config: includes generic mmap constants and defines `arch_mmap_check()` to reject `MAP_FIXED` below `FIRST_USER_ADDRESS`. Dependencies/integration: used by mmap code paths to enforce ARM user-address constraints. Risks/study: depends on `FIRST_USER_ADDRESS`/`EINVAL` from included context; behavior is ABI-visible.

## `sources/bpf-next/arch/arm/include/uapi/asm/perf_regs.h`
Purpose: perf register enumeration for ARM userspace tooling/kernel perf ABI. Important symbols/config: `enum perf_event_arm_regs` from `PERF_REG_ARM_R0` through `PERF_REG_ARM_PC` and `MAX`. Dependencies/integration: used by perf sampling/register dumps. Risks/study: ordinal stability matters.

## `sources/bpf-next/arch/arm/include/uapi/asm/posix_types.h`
Purpose: ARM UAPI low-level kernel typedefs layered atop generic POSIX types. Important symbols/config: defines several 16-bit legacy kernel types and redefines their names as macros for namespace compatibility. Dependencies/integration: installed headers for libc/builds. Risks/study: old-width choices reflect long-standing ARM ABI quirks.

## `sources/bpf-next/arch/arm/include/uapi/asm/ptrace.h`
Purpose: ARM ptrace and user-register ABI definition. Important symbols/config: ARM-specific `PTRACE_*` opcodes, CPSR/processor-mode bit definitions, `struct pt_regs` layout for non-kernel users, register aliases like `ARM_pc`, and `ARM_VFPREGS_SIZE`. Dependencies/integration: central ABI contract for debuggers, signal/core-dump code, syscall entry/exit assembly, and `asm-offsets.c`. Risks/study: this header is heavily coupled to assembly offsets and user-visible debugging ABI; field/order changes are highly constrained.

## `sources/bpf-next/arch/arm/include/uapi/asm/setup.h`
Purpose: ARM boot parameter ATAG ABI definitions. Important symbols/config: `ATAG_*` constants, tag payload structs, generic `struct tag`, iterator helpers (`tag_next`, `tag_size`, `for_each_tag`). Dependencies/integration: consumed by bootloaders, `atags_*` kernel code, and proc export. Risks/study: old but still ABI-significant; helpers rely on word-sized tag lengths.

## `sources/bpf-next/arch/arm/include/uapi/asm/sigcontext.h`
Purpose: user-visible signal context layout. Important symbols/config: `struct sigcontext` containing trap metadata, ARM GPRs, CPSR, and fault address. Dependencies/integration: signal frame construction/restoration and libc signal trampolines depend on this exact layout. Risks/study: “append only” comment highlights ABI immutability.

## `sources/bpf-next/arch/arm/include/uapi/asm/signal.h`
Purpose: ARM signal-number and signal-action UAPI. Important symbols/config: classic signal numbers, `SIGRTMIN/MAX`, ARM-specific flags like `SA_THIRTYTWO`/`SA_RESTORER`, `struct sigaction` for non-kernel consumers, `stack_t`. Dependencies/integration: userspace libc/kernel signal ABI. Risks/study: mixes legacy ARM semantics with generic signal defs; exact numbers and struct layout are ABI.

## `sources/bpf-next/arch/arm/include/uapi/asm/stat.h`
Purpose: ARM `stat`/`stat64` UAPI layout definitions. Important symbols/config: legacy `__old_kernel_stat`, endian-conditional field packing in `struct stat`, padded `struct stat64`, `STAT64_HAS_BROKEN_ST_INO`. Dependencies/integration: syscall ABI for file metadata and compat behavior. Risks/study: padding and endian branches are easy ABI footguns; comments explain why the odd layout persists.

## `sources/bpf-next/arch/arm/include/uapi/asm/statfs.h`
Purpose: ARM `statfs64` packing policy. Important symbols/config: `ARCH_PACK_STATFS64` packed/aligned attribute, then generic statfs inclusion. Dependencies/integration: smooths EABI padding differences for dual-ABI support. Risks/study: small header, but packing choice is ABI-sensitive.

## `sources/bpf-next/arch/arm/include/uapi/asm/swab.h`
Purpose: ARM UAPI byte-swap helper implementation, mainly 32-bit swab. Important symbols/config: `__SWAB_64_THRU_32__`, inline `__arch_swab32()` with inline asm fast path on non-Thumb/non-constant input. Dependencies/integration: userspace/kernel-header consumers can use optimized ARM swab semantics. Risks/study: conditioned on compiler mode and architecture; this is performance-sensitive but ABI-neutral.

## `sources/bpf-next/arch/arm/include/uapi/asm/types.h`
Purpose: ARM UAPI type-model normalization for mixed freestanding/stdint builds. Important symbols/config: forcibly redefines GCC builtin type macros `__INT32_TYPE__`, `__UINT32_TYPE__`, `__UINTPTR_TYPE__` to match kernel expectations. Dependencies/integration: avoids conflicts when including both kernel headers and `stdint.h`, especially with NEON/freestanding builds. Risks/study: unusual but intentional compiler-environment hack; study the explanatory comment carefully.

## `sources/bpf-next/arch/arm/include/uapi/asm/unistd.h`
Purpose: ARM syscall-number UAPI selection and private ARM syscall definitions. Important symbols/config: `__NR_OABI_SYSCALL_BASE`, `__NR_SYSCALL_BASE`, EABI vs OABI include switch, `__NR_sync_file_range2`, and `__ARM_NR_*` private SWIs. Dependencies/integration: consumed by libc/syscall wrappers and mirrored by syscall-entry assembly. Risks/study: tightly coupled to generated `unistd-*.h` and `entry-common.S`; ABI-critical.

## `sources/bpf-next/arch/arm/kernel/Makefile`
Purpose: build graph for `arch/arm/kernel`. Important symbols/config: object lists gated by many `CONFIG_*` options, tracing-related `CFLAGS_REMOVE_*`, `always-$(KBUILD_BUILTIN) := vmlinux.lds`, and special `head-inflate-data.o` frame-size relaxation. Dependencies/integration: drives which core arch objects participate in the ARM kernel build. Risks/study: config gating here explains why many source files are optional or mutually exclusive.

## `sources/bpf-next/arch/arm/kernel/arch_timer.c`
Purpose: hooks the architected ARM timer into the generic delay-loop framework. Important symbols/config: wrapper `arch_timer_read_counter_long()`, static `arch_delay_timer`, `arch_timer_delay_timer_register()`, and `arch_timer_arch_init()` returning `-ENXIO` when the timer rate is zero. Dependencies/integration: depends on `asm/arch_timer.h`, `asm/delay.h`, and `clocksource/arm_arch_timer.h`; run during ARM timer init. Risks/study: only registers the delay timer if firmware/hardware exposes a valid rate.

## `sources/bpf-next/arch/arm/kernel/armksyms.c`
Purpose: exports ARM architecture helper symbols to loadable modules. Important symbols/config: broad `EXPORT_SYMBOL()` list for delay ops, checksum/string/io helpers, user-copy functions, libgcc/AEABI helpers, bitops, ftrace, phys/virt patching, and SMCCC entry points. Dependencies/integration: bridges core arch implementation to modules and compiler-generated runtime needs. Risks/study: exported symbol set reflects ABI expectations for modules; missing/conditional exports often explain module link failures.

## `sources/bpf-next/arch/arm/kernel/asm-offsets.c`
Purpose: generates assembly-visible constants from C structure/layout definitions. Important symbols/config: many `DEFINE()` calls for `task_struct`, `thread_info`, `pt_regs`, signal frames, cache, MM, MPU, kexec, SMCCC, and DMA constants. Dependencies/integration: includes kernel/arch headers and emits data consumed by `asm-offsets.h`, which in turn drives entry and low-level assembly. Risks/study: central C/asm contract file; mismatches here manifest as catastrophic low-level corruption.

## `sources/bpf-next/arch/arm/kernel/atags.h`
Purpose: internal ATAG helper declarations plus no-ATAGS fallback. Important symbols/config: `convert_to_tag_list()`, `setup_machine_tags()`, and a `!CONFIG_ATAGS` inline stub that prints and spins forever. Dependencies/integration: used by early boot setup code. Risks/study: the fallback makes lack of ATAGS support fatal on this path.

## `sources/bpf-next/arch/arm/kernel/atags_compat.c`
Purpose: converts deprecated `param_struct` boot parameters into standard ATAG lists. Important symbols/config: legacy `struct param_struct`, helper `memtag()`, `build_tag_list()`, and public `convert_to_tag_list()`. Dependencies/integration: uses UAPI `asm/setup.h` tag definitions and runs only when old bootloader parameter blocks are detected. Risks/study: compatibility-only path with machine-specific conditionals; uses integer-pointer arithmetic and in-place `memmove`, so layout assumptions are delicate.

## `sources/bpf-next/arch/arm/kernel/atags_parse.c`
Purpose: parses ATAG boot parameter lists and applies them to early ARM kernel state. Important symbols/config: `default_tags`, per-tag parsers registered via `__tagtable`, `parse_tags()`, `squash_mem_tags()`, and `setup_machine_tags()`. Dependencies/integration: ties bootloader-provided tags to memory setup, initrd, command line, machine selection, and `save_atags()`. Risks/study: supports fallback/default tags and deprecated param conversion; command-line policy depends on `CONFIG_CMDLINE_*`.

## `sources/bpf-next/arch/arm/kernel/atags_proc.c`
Purpose: preserves boot ATAGs and exposes them in `/proc/atags`. Important symbols/config: `struct buffer`, `BOOT_PARAMS_SIZE`, `atags_copy`, `save_atags()`, and `init_atags_procfs()` registered as `arch_initcall`. Dependencies/integration: depends on procfs and ATAG parser saving the raw tag block early. Risks/study: fixed-size `atags_copy` truncates anything beyond 1536 bytes; proc export is best-effort and memory-backed.

## `sources/bpf-next/arch/arm/kernel/bios32.c`
Purpose: ARM PCI BIOS-style support layer and fixup collection. Important symbols/config: status reporting helpers, many `DECLARE_PCI_FIXUP_HEADER()` device quirks, bus feature negotiation in `pcibios_fixup_bus()`, swizzle/map IRQ helpers, bridge/resource initialization, `pci_common_init_dev()`, and resource alignment logic. Dependencies/integration: depends on generic PCI core plus ARM `hw_pci`/`pci_sys_data` platform hooks. Risks/study: mixes generic ARM PCI glue with board-era device quirks; resource window setup and fixups are the main integration hotspots.

## `sources/bpf-next/arch/arm/kernel/bugs.c`
Purpose: final CPU/arch bug checks during init. Important symbols/config: `check_other_bugs()` calling `cpu_check_bugs` under `MULTI_CPU`, and `arch_cpu_finalize_init()` invoking write-buffer and other bug checks. Dependencies/integration: late early-boot hook into processor-specific bug handlers. Risks/study: tiny dispatcher; real behavior lives behind function pointers/macros from included arch headers.

## `sources/bpf-next/arch/arm/kernel/cacheinfo.c`
Purpose: populates ARM cacheinfo from architectural registers and DT fallback data. Important symbols/config: CLIDR/CTR field macros, `cache_line_size_cp15()`, `cache_line_size()`, `detect_cache_level()`, `early_cache_level()`, `init_cache_level()`, and `populate_cache_leaves()`. Dependencies/integration: uses CPUID helpers, `linux/cacheinfo.h`, and OF cache-level queries. Risks/study: only fully supports ARMv7+ CLIDR/CTR format; external unified caches may come only from firmware data.

## `sources/bpf-next/arch/arm/kernel/cpuidle.c`
Purpose: ARM cpuidle method dispatch and per-CPU ops initialization from DT. Important symbols/config: linker table `__cpuidle_method_of_table`, per-CPU `cpuidle_ops`, `arm_cpuidle_simple_enter()`, `arm_cpuidle_suspend()`, `arm_cpuidle_get_ops()`, `arm_cpuidle_read_ops()`, and `arm_cpuidle_init()`. Dependencies/integration: reads `enable-method` from CPU DT nodes and copies `__initconst` ops into persistent storage. Risks/study: failure modes are explicit (`-ENOENT`, `-EOPNOTSUPP`, etc.); suspend path assumes registered ops provide both `init` and `suspend`.

## `sources/bpf-next/arch/arm/kernel/crash_dump.c`
Purpose: old-memory page copy helper for crash dump / kdump reads. Important symbols/config: `copy_oldmem_page()` maps a PFN with `ioremap`, copies out via `copy_to_iter`, then unmaps. Dependencies/integration: used by generic crash-dump infrastructure on ARM. Risks/study: maps a whole page per request; partial-copy semantics come from `copy_to_iter()` return value.

## `sources/bpf-next/arch/arm/kernel/debug.S`
Purpose: core low-level ARM debug output routines (`printascii`, `printch`, `printhex*`) used before normal consoles work. Important symbols/config: includes `CONFIG_DEBUG_LL_INCLUDE` unless semihosting, MMU-aware `addruart_current`, newline `\n` to `\r\n` handling, optional flow control, and semihosting alternate implementation. Dependencies/integration: all SoC-specific debug headers must supply the UART macro contract used here. Risks/study: central early-debug path; hangs usually trace back to backend macro behavior or bad MMU phys/virt selection.

## `sources/bpf-next/arch/arm/kernel/devtree.c`
Purpose: device-tree-based machine selection and CPU-map/SMP-method setup. Important symbols/config: `__cpu_method_of_table`, `set_smp_ops_by_method()`, `arm_dt_init_cpu_maps()`, `arch_match_cpu_phys_id()`, `arch_get_next_mach()`, and `setup_machine_fdt()`. Dependencies/integration: ties DT compatible matching to `machine_desc`, early DT scanning, SMP ops selection, and logical CPU map construction. Risks/study: CPU-map build is strict about MPIDR uniqueness and boot CPU presence; otherwise it falls back to defaults.

## `sources/bpf-next/arch/arm/kernel/dma.c`
Purpose: front-end for legacy ARM ISA-style DMA channel management. Important symbols/config: global `dma_spin_lock`, `dma_chan[]`, `isa_dma_add()`, `request_dma/free_dma`, setters for SG/address/count/mode, enable/disable, residue/speed helpers, and optional `/proc/dma` export. Dependencies/integration: delegates hardware behavior to per-channel `dma->d_ops`. Risks/study: older API style with loose validation; several paths `BUG()` or log loudly on misuse, and many operations assume caller serialized lifecycle correctly.

## `sources/bpf-next/arch/arm/kernel/early_printk.c`
Purpose: registers an early boot console backed by `printascii()`. Important symbols/config: chunked `early_write()` using a 128-byte buffer, `early_console_dev`, and `early_param("earlyprintk", setup_early_printk)`. Dependencies/integration: sits on top of low-level debug assembly output and the generic console framework. Risks/study: write path copies to a temporary NUL-terminated buffer because `printascii()` expects C strings.

## `sources/bpf-next/arch/arm/kernel/efi.c`
Purpose: ARM EFI memory mapping and permission finalization. Important symbols/config: page-permission callback `set_permissions()`, `efi_set_mapping_permissions()`, `efi_create_mapping()`, `efi_arch_tables`, `load_cpu_state_table()`, and `arm_efi_init()`. Dependencies/integration: bridges EFI memory descriptors to ARM page mappings and validates firmware CPU state around `ExitBootServices()`. Risks/study: permission tightening only runs when page mappings are guaranteed; section-mapped regions intentionally skip `apply_to_page_range()`.

## `sources/bpf-next/arch/arm/kernel/elf.c`
Purpose: ARM ELF ABI policy: arch checks, process personality, execute-permission defaults, and FDPIC layout tweaks. Important symbols/config: `elf_check_arch()`, `elf_set_personality()`, `arm_elf_read_implies_exec()`, and `elf_fdpic_arch_lay_out_mm()`. Dependencies/integration: uses UAPI hwcap bits and current-task flags to enforce ARM-specific ELF semantics. Risks/study: mixes historical OABI/APCS26/FPA compatibility with newer hwcap checks; subtle user ABI logic lives here.

## `sources/bpf-next/arch/arm/kernel/entry-armv.S`
Purpose: primary ARMv3+ exception, syscall, context-switch, vector-stub, and kuser-helper assembly for non-v7M CPUs. Important symbols/config: exception entry macros (`svc_entry`, `usr_entry`, `irq_handler`, abort helpers), handlers like `__irq_usr`, `__dabt_svc`, `__switch_to`, vector tables, `__kuser_*` helpers, and optional branch-history hardening paths. Dependencies/integration: deeply coupled to `entry-header.S`, `asm-offsets`, processor abort hooks, tracing, KASAN/VMAP stack, and syscall tables. Risks/study: this is one of the highest-risk files in the arch: register save layouts, CPSR/SPSR transitions, overflow handling, and user-helper restart fixups must all stay exact.

## `sources/bpf-next/arch/arm/kernel/entry-common.S`
Purpose: shared syscall entry/exit logic around `vector_swi`, fast/slow return paths, tracing hooks, and syscall tables. Important symbols/config: `ret_fast_syscall`, `ret_to_user`, `vector_swi`, OABI/EABI decoding, `invoke_syscall`, special wrappers (`sys_mmap2`, `sys_*64_wrapper`), and native/OABI syscall tables. Dependencies/integration: sits on top of the register layout/macros from `entry-header.S` and generated syscall-number headers. Risks/study: ABI decoding is subtle, especially mixed OABI compatibility and restart/tracing paths.

## `sources/bpf-next/arch/arm/kernel/entry-ftrace.S`
Purpose: ARM assembly glue for mcount, dynamic ftrace, function-graph tracing, and optional regs tracing. Important symbols/config: `__gnu_mcount_nc`, `ftrace_caller`, `ftrace_regs_caller`, graph variants, `return_to_handler`, and init trampolines. Dependencies/integration: paired closely with `ftrace.c`, compiler `-pg` calling conventions, and unwind metadata. Risks/study: stack/register choreography is exacting; even small changes can break tracing or unwinding.

## `sources/bpf-next/arch/arm/kernel/entry-header.S`
Purpose: macro layer shared by entry assembly files. Important symbols/config: bad-abort codes, `S_OFF`, stack/register save/restore macros, v7M exception helpers, `svc_exit`, `restore_user_regs`, context-tracking hooks, syscall invocation helper, and VMAP-stack overflow detection. Dependencies/integration: foundational contract for `entry-armv.S`, `entry-common.S`, and `entry-v7m.S`; uses `asm-offsets.h` and thread-info layout. Risks/study: this is the reusable machinery behind all exception handling, so layout changes ripple everywhere.

## `sources/bpf-next/arch/arm/kernel/entry-v7m.S`
Purpose: ARMv7-M specific exception entry, IRQ, PendSV, context switch, and vector table. Important symbols/config: `v7m_exception_entry`, `__irq_entry`, `__pendsv_entry`, `__switch_to`, `vector_table`, and `exc_ret`. Dependencies/integration: relies on `entry-header.S`’s v7M helpers and Cortex-M SCB register definitions. Risks/study: explicitly does not support `CONFIG_TRACE_IRQFLAGS`; exception-frame format and PSP/MSP handling are the core study points.

## `sources/bpf-next/arch/arm/kernel/fiq.c`
Purpose: generic ARM FIQ ownership/stacking and handler installation framework. Important symbols/config: default owner `fiq_def_op`, `current_fiq`, `set_fiq_handler()`, `claim_fiq()`, `release_fiq()`, `enable_fiq()/disable_fiq()`, and `init_FIQ()`. Dependencies/integration: interacts with vector page memory, `fiqasm.S` register save/restore helpers, and IRQ controller numbering. Risks/study: ownership is stack-like and cooperative; misuse of relinquish/reacquire callbacks can strand the system without the expected FIQ handler.

## `sources/bpf-next/arch/arm/kernel/fiqasm.S`
Purpose: assembly helpers to save/restore banked FIQ registers. Important symbols/config: `__set_fiq_regs` and `__get_fiq_regs`, switching CPSR to FIQ mode while interrupts stay masked. Dependencies/integration: exported and called from `fiq.c`. Risks/study: compact but privileged-mode sensitive; banked-register assumptions are architecture-specific.

## `sources/bpf-next/arch/arm/kernel/ftrace.c`
Purpose: ARM dynamic ftrace and function-graph runtime patching implementation. Important symbols/config: ARM/Thumb `NOP` replacement for `push {lr}; bl __gnu_mcount_nc`, `arch_ftrace_update_code()`, address adjustment for init text, branch generation via `arm_gen_branch*_`, `ftrace_modify_code()`, make-call/make-nop paths, and graph-caller enable/disable. Dependencies/integration: works with `entry-ftrace.S`, text patching, stop_machine, module PLTs, unwind support, and tracing core. Risks/study: code-patching correctness and init-text veneer handling are the main tricky parts.

## `sources/bpf-next/arch/arm/kernel/head-common.S`
Purpose: shared early-boot support used by MMU and NOMMU heads. Important symbols/config: `__vet_atags`, `__mmap_switched`, `__lookup_processor_type`, error printers/loops, and boot-time data table `__mmap_switched_data`. Dependencies/integration: bridges from pre-MMU assembly into C `start_kernel`, saving processor/machine/atags state on the way. Risks/study: this is early-boot critical-path code; only a tiny environment is valid here.

## `sources/bpf-next/arch/arm/kernel/head-inflate-data.c`
Purpose: early XIP `.data` decompressor used before normal kernel services exist. Important symbols/config: `__inflate_kernel_data()`, stack-allocated `z_stream_s` and `inflate_state`, gzip header check, and direct use of bundled zlib internals. Dependencies/integration: called from `head-common.S` when `CONFIG_XIP_DEFLATED_DATA` is enabled. Risks/study: cannot touch global state or allocate memory; direct inclusion of internal zlib headers is intentional and tightly scoped.

## `sources/bpf-next/arch/arm/kernel/head-nommu.S`
Purpose: non-MMU ARM kernel entry and optional MPU setup path. Important symbols/config: `stext`, `secondary_startup`, `__after_proc_init`, PMSAv7/PMSAv8 MPU setup routines, and included `head-common.S`. Dependencies/integration: used on NOMMU/MPU systems, sharing processor lookup and C handoff with the MMU head but configuring control registers/MPU instead of page tables. Risks/study: many branches depend on CPU class (`CP15`, `V7M`, PMSA version); study with the relevant config in mind.

## `sources/bpf-next/arch/arm/kernel/head.S`
Purpose: primary MMU-enabled ARM kernel bootstrap, page-table construction, CPU init handoff, MMU enable, and secondary CPU bring-up. Important symbols/config: `swapper_pg_dir`, `PG_DIR_SIZE`, `stext`, `__create_page_tables`, `__enable_mmu`, `__turn_mmu_on`, SMP secondary startup, and optional SMP-on-UP fixups. Dependencies/integration: central boot path coupled to procinfo, page-table format, debug LL mapping, and `head-common.S`. Risks/study: one of the most critical files in the arch; address calculations, section mappings, and early identity map behavior are all boot-blocking if wrong.

## `sources/bpf-next/arch/arm/kernel/head.h`
Purpose: tiny early-boot C header for XIP data inflation. Important symbols/config: externs for `__data_loc`, `_edata_loc`, `_sdata`, and declaration of `__inflate_kernel_data()`. Dependencies/integration: shared between boot-time C decompressor code and linker-provided symbols. Risks/study: small, but symbols must match linker script expectations.

## `sources/bpf-next/arch/arm/kernel/hibernate.c`
Purpose: ARM hibernation save/restore plumbing. Important symbols/config: `pfn_is_nosave()`, processor state save/restore around FIQ, `arch_save_image()`, `swsusp_arch_suspend()`, `arch_restore_image()`, `resume_stack`, and `swsusp_arch_resume()`. Dependencies/integration: uses `cpu_suspend`, idmap switching, `restore_pblist`, and soft restart into `cpu_resume`. Risks/study: resume runs on a temporary `__nosavedata` stack because normal stack memory gets restored underneath execution.
