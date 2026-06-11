## `sources/bpf-next/arch/mips/dec/ioasic-irq.c`
Purpose: defines DEC I/O ASIC IRQ chips and per-line handler selection. Key symbols: `ioasic_irq_base`, `unmask_ioasic_irq`, `mask_ioasic_irq`, `ack_ioasic_irq`, `clear_ioasic_dma_irq`, `IO_IRQ_DMA_INFO`, `init_ioasic_irqs()`. Dependencies/integration: uses `ioasic_read/write()`, `IO_REG_SIMR/SIR`, Linux `irq_chip` + `irq_set_chip_and_handler()`, and is called from DEC board setup. Risks/study: masking uses `d->irq - ioasic_irq_base`, so base must be set consistently; DMA lines are split between `handle_edge_irq` and `handle_fasteoi_irq` based on informational vs error semantics.

## `sources/bpf-next/arch/mips/dec/kn01-berr.c`
Purpose: KN01 bus/parity error handling for exceptions and asynchronous bus interrupts. Key symbols: `cached_kn01_csr`, `kn01_lock`, `dec_kn01_be_ack()`, `dec_kn01_be_backend()`, `dec_kn01_be_handler()`, `dec_kn01_be_interrupt()`, `dec_kn01_be_init()`, `BARRIER`. Dependencies/integration: touches KN01 CSR/ERRADDR MMIO, decodes load instructions via `union mips_instruction`, probes TLB state for translated addresses, and plugs into `mips_set_be_handler()` plus IRQ registration from `setup.c`. Risks/study: address reconstruction for read faults is heuristic and architecture-sensitive; async interrupt path explicitly notes EPC/RA may be irrelevant; CSR low bits are write-only so the cache must stay authoritative.

## `sources/bpf-next/arch/mips/dec/kn02-irq.c`
Purpose: implements interrupt masking/acking for KN02 CSR-driven interrupts. Key symbols: `cached_kn02_csr`, `kn02_irq_base`, `unmask_kn02_irq`, `mask_kn02_irq`, `ack_kn02_irq`, `kn02_irq_type`, `init_kn02_irqs()`. Dependencies/integration: accesses KN02 CSR MMIO, installs `handle_level_irq` for each KN02 IRQ line, and is used by KN02 board init in `setup.c`. Risks/study: enable bits live in CSR upper half (`+16`), while low bits are status/write-only territory, so stale `cached_kn02_csr` would corrupt control writes.

## `sources/bpf-next/arch/mips/dec/kn02xa-berr.c`
Purpose: bus error backend for KN02-BA/CA and KN04 derivatives with parity logic. Key symbols: `dec_kn02xa_be_ack()`, `dec_kn02xa_be_backend()`, `dec_kn02xa_be_handler()`, `dec_kn02xa_be_interrupt()`, `dec_kn02xa_be_init()`, `KN02XA_MER/EAR`, `lanestat`. Dependencies/integration: uses MER/EAR/MMIO registers, ratelimited logging, and optional KN04 mainboard CSR enable via `current_cpu_type() == CPU_R4000SC`; registered from DEC setup as both BE exception handler and IRQ handler. Risks/study: backend assumes CPU-originated errors (“No DMA errors?” comment); address classification uses a hard 256MB split between memory and TC/I/O.

## `sources/bpf-next/arch/mips/dec/platform.c`
Purpose: registers the DEC RTC as a `rtc_cmos` platform device. Key symbols: `dec_rtc_resources`, `dec_rtc_info`, `dec_rtc_device`, `dec_add_devices()`, `device_initcall`. Dependencies/integration: relies on `RTC_PORT(0)` plus global `dec_kn_slot_size` set during DEC PROM identification; feeds `cmos_rtc_board_info` to the generic CMOS RTC driver. Risks/study: resource sizing is entirely derived from prior platform init, so wrong slot size/base propagates directly into the registered MMIO region.

## `sources/bpf-next/arch/mips/dec/prom/Makefile`
Purpose: selects which DEC PROM support objects are built into the local PROM library. Key configuration: always builds `init.o memory.o cmdline.o identify.o console.o`; conditionally adds `locore.o` for `CONFIG_CPU_R3000`. Integration: this makefile defines the DEC firmware bootstrap surface consumed by early arch init. Study note: `locore.o` only exists for the R3000 PMAX probing path.

## `sources/bpf-next/arch/mips/dec/prom/cmdline.c`
Purpose: copies firmware argv strings into `arcs_cmdline`. Key symbols: `prom_init_cmdline()`, `prom_is_rex()`, `start_arg`, `arcs_cmdline`. Dependencies/integration: DEC `prom_init()` passes `argc/argv/magic`; REX firmware skips two leading args while non-REX skips one. Risks/study: uses repeated `strcat()` with no visible bounds checking, so correctness depends on firmware-provided argument length fitting `COMMAND_LINE_SIZE`.

## `sources/bpf-next/arch/mips/dec/prom/console.c`
Purpose: early boot console backed by DEC PROM `prom_printf()`. Key symbols: `prom_console_write()`, `promcons`, `register_prom_console()`. Dependencies/integration: uses Linux console core with `CON_BOOT|CON_PRINTBUFFER`; write path chunks output into 80-byte temporary strings because PROM API is format-string based. Risks/study: chunking avoids overrunning the local buffer but does not add newline translation or locking.

## `sources/bpf-next/arch/mips/dec/prom/dectypes.h`
Purpose: firmware/board type numeric constants used when decoding DEC PROM system IDs. Key symbols: `DS2100_3100`, `DS5000_200`, `DS5000_1XX`, `DS5000_2X0`, `DS5000_XX`, `DS5100`, etc. Integration: included by `identify.c` to translate PROM `systype` values into Linux `mips_machtype`. Study note: values are firmware-facing IDs, not Linux machine IDs.

## `sources/bpf-next/arch/mips/dec/prom/identify.c`
Purpose: identifies the DEC machine model and initializes essential platform address globals very early. Key symbols: `dec_system_strings`, `get_system_type()`, `dec_rtc_base`, `prom_init_kn01/kn230/kn02/kn02xa/kn03`, `prom_identify_arch()`. Dependencies/integration: consumes DEC PROM env/sysid helpers, sets `mips_machtype`, `dec_kn_slot_base/size`, `dec_tc_bus`, `ioasic_base`, `dec_rtc_base`, and even distinguishes DS5900 from DS5000/2X0 using `ioasic_read(IO_REG_SIR)`. Risks/study: unknown systems fall back to `MACH_DSUNKNOWN`; initialization order matters because later RTC/platform/IRQ code depends on these globals.

## `sources/bpf-next/arch/mips/dec/prom/init.c`
Purpose: DEC PROM bootstrap entry that wires PROM callbacks, sanity-checks CPU family, installs early console, then initializes memory, machine type, and cmdline. Key symbols: `which_prom()`, PROM callback function pointers like `__rex_getsysid`, `__prom_printf`, `prom_init()`. Dependencies/integration: consumes `fw_arg0..3`, REX vs PMAX PROM vector layouts, `register_prom_console()`, `prom_meminit()`, `prom_identify_arch()`, `prom_init_cmdline()`. Risks/study: CPU mismatch paths hard-stop via `dec_machine_halt()`; PROM ABI is encoded through raw function-pointer casts from firmware vector slots.

## `sources/bpf-next/arch/mips/dec/prom/locore.S`
Purpose: tiny early exception handler used during PMAX memory sizing. Key symbols: `genexcept_early`, global `mem_err`, CP0 `STATUS`/`EPC`, `rfe`. Dependencies/integration: copied into exception vector space by `pmax_setup_memory_region()` and signals fault occurrence by storing into `mem_err`. Risks/study: deliberately skips the faulting instruction by `EPC += 4`; this is only safe for the constrained memory-probe use case.

## `sources/bpf-next/arch/mips/dec/prom/memory.c`
Purpose: discovers memory either by PMAX probing or REX firmware bitmap parsing, then frees unused PROM memory later. Key symbols: `mem_err`, `pmax_setup_memory_region()`, `rex_setup_memory_region()`, `prom_meminit()`, `prom_free_prom_memory()`, `CHUNK_SIZE`. Dependencies/integration: PMAX path installs `genexcept_early` at `CKSEG0+0x80` and probes KSEG1 in 4MB increments; REX path uses `rex_getbitmap()` into a fixed temp area and feeds `memblock_add()`. Risks/study: PMAX probing is hardcoded and capped below 480MB; REX parsing only adds full page groups and uses a fixed scratch address `0x28000`.

## `sources/bpf-next/arch/mips/dec/reset.c`
Purpose: restart/halt/poweroff hooks for DECstations by jumping back to PROM. Key symbols: `back_to_prom()`, `dec_machine_restart()`, `dec_machine_halt()`, `dec_machine_power_off()`, `dec_intr_halt()`. Dependencies/integration: uses fixed PROM entry `CKSEG1ADDR(0x1fc00000)` and is installed by DEC platform setup. Risks/study: `power_off` is just halt-to-PROM because hardware lacks a software power switch.

## `sources/bpf-next/arch/mips/dec/setup.c`
Purpose: central DEC machine setup for bus errors, interrupt routing tables, board IRQ priorities, and IRQ registration. Key symbols: global `dec_kn_slot_base/size`, `dec_tc_bus`, `ioasic_base`, `dec_interrupt[]`, `cpu_mask_nr_tbl`, `asic_mask_nr_tbl`, `dec_be_init()`, `dec_init_kn*()`, `arch_init_irq()`. Dependencies/integration: ties together machine ID from PROM, board-specific IRQ maps, `mips_cpu_irq_init()`, `init_kn02_irqs()`, `init_ioasic_irqs()`, BE handlers, and late registration of FPU/cascade/bus/HALT IRQs. Risks/study: routing tables are large static truth tables and easy to drift; several machines still `panic("Don't know how to set this up!")`; FPU/HALT IRQs are conditionally removed based on CPU capabilities.

## `sources/bpf-next/arch/mips/dec/tc.c`
Purpose: TURBOchannel helpers for safe slot access, bus description, and per-slot IRQ lookup. Key symbols: `tc_preadb()`, `tc_bus_get_info()`, `tc_device_get_irq()`. Dependencies/integration: uses REX `rex_gettcinfo()` / `rex_slot_address()`, global `dec_tc_bus`, `mips_machtype`, and `dec_interrupt[]`; consumed by the generic TC subsystem. Risks/study: DS5000/200 special-cases onboard devices as pseudo-slots 5 and 6; the DS5000/2X0 path intentionally falls through to set `num_tcslots`.

## `sources/bpf-next/arch/mips/dec/time.c`
Purpose: DEC RTC access plus timer/clocksource/clockevent initialization. Key symbols: `read_persistent_clock64()`, `update_persistent_clock64()`, `plat_time_init()`, `RTC_DEC_YEAR`, `dec_ioasic_clocksource_init()`, `ds1287_clockevent_init()`. Dependencies/integration: uses MC146818/DS1287 RTC, MIPS CP0 count, optional I/O ASIC clocksource, and DEC IRQ mapping for the RTC interrupt. Risks/study: year is reconstructed from a spare RTC byte because PROM resets the visible year to 72/73; RTC update only adjusts minutes/seconds when drift is under 30 minutes; R4k count erratum forces clocksource/event tradeoffs.

## `sources/bpf-next/arch/mips/dec/wbflush.c`
Purpose: selects the correct write-buffer flush primitive per DEC machine. Key symbols: `__wbflush`, `wbflush_setup()`, `wbflush_kn01()`, `wbflush_kn210()`, `wbflush_mips()`. Dependencies/integration: machine selection depends on `mips_machtype`; exported `__wbflush` backs generic MIPS `wbflush()`/barrier behavior. Risks/study: implementations are raw assembly tied to specific coprocessor behavior or uncached reads, so wrong machine classification would break ordering semantics.

## `sources/bpf-next/arch/mips/econet/Kconfig`
Purpose: Kconfig for EcoNet SoC family and bundled DT selection. Key configuration: `SOC_ECONET_EN751221` selects clocks, IRQ_MIPS_CPU, PCI, SMP-related options; optional builtin DT `DTB_ECONET_SMARTFIBER_XP8421_B`. Integration: gates the minimalist `arch/mips/econet` platform code. Study note: help text says the family is single-core, but config still selects `SMP`/`SMP_UP`, signaling reuse of common SMP-capable infrastructure.

## `sources/bpf-next/arch/mips/econet/Makefile`
Purpose: builds the EcoNet platform init object. Key configuration: `obj-y := init.o`. Integration: this directory contributes only the early platform bring-up path.

## `sources/bpf-next/arch/mips/econet/init.c`
Purpose: minimal DT-driven platform bring-up for EcoNet EN75xx. Key symbols: `hw_reset()`, `prom_init()`, `plat_mem_setup()`, `device_tree_init()`, `get_system_type()`, `arch_init_irq()`, `plat_time_init()`. Dependencies/integration: configures early 8250 printk at fixed UART MMIO, resets via `CR_AHB_RSTCR`, obtains DT via `get_fdt()`, initializes IRQs with `irqchip_init()`, and clocks with `of_clk_init()/timer_probe()`. Risks/study: boot hard-panics if no DTB is present; most platform knowledge is fixed-address MMIO rather than discovered.

## `sources/bpf-next/arch/mips/fw/arc/Makefile`
Purpose: selects ARC firmware support objects based on config. Key configuration: `cmdline.o` is always built, `env.o/file.o/identify.o/init.o/misc.o` are skipped under `CONFIG_ARC_CMDLINE_ONLY`, and `memory.o`, `arc_con.o`, `promlib.o` are separately gated. Integration: describes the ARC prom library surface.

## `sources/bpf-next/arch/mips/fw/arc/arc_con.c`
Purpose: registers an ARC PROM-backed console. Key symbols: `prom_console_write()`, `prom_console_setup()`, `arc_cons`, `arc_console_init()`. Dependencies/integration: uses `prom_putchar()` and only enables the console when `prom_flags & PROM_FLAG_USE_AS_CONSOLE`; registered via `console_initcall()`. Risks/study: newline translation is explicit (`\n` -> `\r\n`); no buffering or bounds logic beyond character-at-a-time writes.

## `sources/bpf-next/arch/mips/fw/arc/cmdline.c`
Purpose: constructs `arcs_cmdline` from ARC argv while filtering and remapping firmware variables. Key symbols: `ignored[]`, `used_arc[][2]`, `move_firmware_args()`, `prom_init_cmdline()`. Dependencies/integration: consumes ARC argv pointers from firmware and moves variables like `OSLoadPartition=` to Linux-style `root=` first so later args can override them. Risks/study: copies into `arcs_cmdline` with `strcat()/memcpy()` and no explicit size cap; filtering assumes known firmware variable naming.

## `sources/bpf-next/arch/mips/fw/arc/env.c`
Purpose: thin wrapper for ARC environment-variable lookup. Key symbol: `ArcGetEnvironmentVariable()`. Dependencies/integration: forwards to `ARC_CALL1(get_evar, name)` and is part of the ARCS PROM ABI layer. Study note: return type stays firmware-native (`PCHAR`).

## `sources/bpf-next/arch/mips/fw/arc/file.c`
Purpose: thin wrappers for ARC firmware file I/O. Key symbols: `ArcRead()`, `ArcWrite()`. Dependencies/integration: both are direct `ARC_CALL4` trampolines and underpin console/file access through firmware. Study note: no policy, validation, or translation is added here.

## `sources/bpf-next/arch/mips/fw/arc/identify.c`
Purpose: identifies ARC machines from the root firmware component and sets Linux-visible system type and PROM flags. Key symbols: `struct smatch`, `mach_table[]`, `prom_flags`, `string_to_mach()`, `prom_identify_arch()`, `get_system_type()`. Dependencies/integration: queries firmware root child via `child_component`, maps known `iname` strings to Linux names/flags, and panics on unknown systems. Risks/study: machine matching is string-exact and intentionally fatal when missing.

## `sources/bpf-next/arch/mips/fw/arc/init.c`
Purpose: ARC PROM library initialization. Key symbols: global `romvec`, optional `o32_stk`, `prom_init()`. Dependencies/integration: validates `PSYSTEM_PARAMETER_BLOCK.magic`, initializes cmdline, machine identification, firmware version logging, and memory discovery. Risks/study: invalid PROM magic drops into an infinite loop after logging; on 64-bit+ARC32 builds it reserves a dedicated O32 call stack.

## `sources/bpf-next/arch/mips/fw/arc/memory.c`
Purpose: parses ARC/ARCS memory descriptors into Linux memblock state and later frees firmware temporary regions. Key symbols: `ArcGetMemoryDescriptor()`, `prom_memtype_classify()`, `prom_meminit()`, `prom_free_prom_memory()`, `prom_mem_base/size[]`. Dependencies/integration: classifies descriptor types differently for ARCS vs ARC, reserves permanent/temp firmware areas, and stores temp ranges for later `free_init_pages()`. Risks/study: ignores mirrored RAM below `PHYS_OFFSET`; hard caps tracked temporary regions at 5.

## `sources/bpf-next/arch/mips/fw/arc/misc.c`
Purpose: miscellaneous ARC firmware helpers. Key symbols: `ArcEnterInteractiveMode()`, `ArcGetDisplayStatus()`. Dependencies/integration: disables board cache and local IRQs before transferring control back to firmware interactive mode; display-status query is a direct wrapper. Study note: `ArcEnterInteractiveMode()` is marked `__noreturn` and ends with `unreachable()`.

## `sources/bpf-next/arch/mips/fw/arc/promlib.c`
Purpose: PROM I/O helpers for ARC systems with board-cache handling and ARC32-on-64-bit support. Key symbols: `O32_STATIC`, `prom_putchar()`, `prom_getchar()`. Dependencies/integration: wraps `ArcWrite()`/`ArcRead()` with `bc_disable()/bc_enable()` and keeps static storage in CKSEG0/1 when 64-bit kernels call 32-bit firmware. Risks/study: file comments note ARC read/write may interfere with serial lines; static scratch storage is safe only because usage is effectively UP/serialized.

## `sources/bpf-next/arch/mips/fw/cfe/Makefile`
Purpose: builds the Common Firmware Environment support library. Key configuration: only `cfe_api.o` is built here. Integration: the CFE platform ABI is concentrated into a single translation unit plus its private header.

## `sources/bpf-next/arch/mips/fw/cfe/cfe_api.c`
Purpose: CFE IOCB wrapper library plus fatal-error handoff. Key symbols: `cfe_init()`, `cfe_iocb_dispatch()`, the `cfe_*` device/env/fw helpers, `cfe_die()`, `XPTR_FROM_NATIVE`, `cfe_dispfunc`, `cfe_handle`, `cfe_seal`. Dependencies/integration: every public helper fills a `struct cfe_xiocb` and dispatches to the firmware entry point; `cfe_die()` handles Broadcom CPU quirks before printing and exiting via firmware. Risks/study: `cfe_enumenv()` uses `CFE_CMD_ENV_SET` rather than the defined `CFE_CMD_ENV_ENUM`, which is a visible ABI mismatch worth checking; many helpers assume CFE pointer/register conventions fit the `intptr_t` dispatch trick.

## `sources/bpf-next/arch/mips/fw/cfe/cfe_api_int.h`
Purpose: private CFE IOCB ABI definitions shared by the wrapper implementation. Key symbols: `CFE_CMD_*` constants, `cfe_xptr_t`, `struct cfe_xiocb` and all `xiocb_*` payload structs. Dependencies/integration: this is the binary contract between Linux and CFE firmware, especially pointer-size/signing and parameter-list layouts. Risks/study: `cfe_xptr_t` is signed 64-bit, so pointer casting is intentional and ABI-sensitive.

## `sources/bpf-next/arch/mips/fw/lib/Makefile`
Purpose: generic firmware helper build rules shared across MIPS firmware implementations. Key configuration: always builds `cmdline.o`; adds `call_o32.o` on `CONFIG_64BIT`. Integration: `call_o32.o` is reused by SNI and other 64-bit kernels that need 32-bit firmware calls.

## `sources/bpf-next/arch/mips/fw/lib/call_o32.S`
Purpose: bridges 64/N32 kernel calling conventions to O32 firmware routines, optionally on a switched stack. Key symbols: `call_o32`, `O32_ARGC`, `O32_FRAMESZ`, register save/restore sequence. Dependencies/integration: used by firmware shims such as SNI PROM wrappers; copies up to 32 O32 arguments, preserves static regs/gp/fp, and returns result in `v0`. Risks/study: comments explicitly require both code and pointer arguments to live in KSEGx/KUSEG-style address spaces.

## `sources/bpf-next/arch/mips/fw/lib/cmdline.c`
Purpose: generic firmware arg/env parsing into `arcs_cmdline` plus environment lookup helpers. Key symbols: `fw_init_cmdline()`, `fw_getcmdline()`, `fw_getenv()`, `fw_getenvl()`, globals `fw_argc`, `_fw_argv`, `_fw_envp`. Dependencies/integration: validates raw firmware pointers against CKSEG0 conventions, supports both YAMON `"name","value"` and U-Boot `"name=value"` env formats, and is reused by generic board fixups. Risks/study: address validation is minimal and architecture-specific; command line building uses `strlcat()`, so truncation is possible but bounded.

## `sources/bpf-next/arch/mips/fw/sni/Makefile`
Purpose: optional build rule for SNI PROM support. Key configuration: `sniprom.o` is built only with `CONFIG_FW_SNIPROM`. Integration: isolates SNI legacy firmware handling.

## `sources/bpf-next/arch/mips/fw/sni/sniprom.c`
Purpose: SNI RM PROM wrappers, memory discovery, and cmdline import. Key symbols: PROM vector macros, `_prom_putchar/_prom_getenv/_prom_get_memconf/_prom_get_hwconf`, `prom_putchar()`, `prom_getenv()`, `prom_get_hwconf()`, `sni_mem_init()`, `prom_init()`. Dependencies/integration: on 64-bit it calls 32-bit PROM entries through `call_o32`; memory banks come from PROM plus board-type fixups; cmdline is concatenated from PROM argv. Risks/study: fixed PROM vector addresses and handcrafted bank translation are platform-fragile; cmdline import again uses unbounded `strcat()`.

## `sources/bpf-next/arch/mips/generic/Kconfig`
Purpose: Kconfig for the generic MIPS kernel, legacy board fallback, DT/FIT bundling, and several board families. Key configuration: `LEGACY_BOARDS`, `YAMON_DT_SHIM`, legacy board toggles, builtin FIT FDT selectors, and generic board-family booleans like `BOARD_INGENIC` / `VIRT_BOARD_RANCHU`. Integration: drives which board descriptors and bundled DTBs are present in `arch/mips/generic`. Study note: this file defines the policy split between UHI/FDT boot and legacy detection.

## `sources/bpf-next/arch/mips/generic/Makefile`
Purpose: build rules for generic MIPS machine support. Key configuration: always builds `init.o irq.o proc.o` under `CONFIG_MACH_GENERIC_CORE`; conditionally adds board descriptors and `yamon-dt.o`. Integration: this is the dispatch table backing the generic-machine framework.

## `sources/bpf-next/arch/mips/generic/board-boston.its.S`
Purpose: FIT image snippet for bundling the Boston board DTB. Key symbols/config: image `fdt-boston` includes `boot/dts/img/boston.dtb`; configuration `conf-boston` binds it to `kernel`. Integration: composed with generic `vmlinux.its.S` to generate multi-image FIT output. Study note: only DT inclusion/hash metadata lives here.

## `sources/bpf-next/arch/mips/generic/board-ingenic.c`
Purpose: generic-machine descriptor and FDT fixups for Ingenic SoCs, plus simple halt/suspend behavior. Key symbols: `ingenic_get_system_type()`, `ingenic_force_12M_ext()`, `ingenic_fixup_fdt()`, `ingenic_of_match[]`, `MIPS_MACHINE(ingenic)`, `ingenic_pm_init()`. Dependencies/integration: matches on DT compatibles, sets `mips_machtype/system_type`, optionally injects a 32MB `/memory` for `qi,lb60`, tweaks CGU oscillator divider on older SoCs, and installs XBurst halt/suspend ops. Risks/study: direct early `ioremap()`/CGU writes are tied to legacy clock assumptions; fixups mutate hardware based on DT clock-frequency thresholds.

## `sources/bpf-next/arch/mips/generic/board-jaguar2.its.S`
Purpose: FIT DTB packaging for Jaguar2 boards. Key symbols/config: includes `jaguar2_pcb110.dtb` and `jaguar2_pcb111.dtb`; configurations `pcb110` and `pcb111` also reference `ramdisk`. Integration: board-specific DT selection only. Study note: unlike some simpler FIT snippets, this one expects an initramfs image as part of the config.

## `sources/bpf-next/arch/mips/generic/board-luton.its.S`
Purpose: FIT DTB packaging for the Luton board. Key symbols/config: image `fdt-luton_pcb091`; config `pcb091`. Integration: minimal DT-only board selector for FIT boot.

## `sources/bpf-next/arch/mips/generic/board-marduk.its.S`
Purpose: FIT DTB packaging for Img Pistachio Marduk. Key symbols/config: `fdt-marduk` includes `boot/dts/img/pistachio_marduk.dtb`; config `conf-marduk` selects it. Integration: no board logic, only image assembly metadata.

## `sources/bpf-next/arch/mips/generic/board-ni169445.its.S`
Purpose: FIT DTB packaging for NI 169445. Key symbols/config: `fdt-ni169445` and config `conf-ni169445`. Integration: board-specific DT inclusion only.

## `sources/bpf-next/arch/mips/generic/board-ocelot.c`
Purpose: legacy detection/fixup path for Ocelot boards. Key symbols: `ocelot_detect()`, `ocelot_earlyprintk_init()`, `ocelot_fixup_fdt()`, `MIPS_MACHINE(ocelot)`, builtin `__dtb_ocelot_pcb123_begin`. Dependencies/integration: probes for a RedBoot-installed TLB entry, reads a chip ID register, optionally copies bootloader cmdline into `arcs_cmdline`, then defers early printk setup via `late_time_init`. Risks/study: detection assumes the bootloader’s TLB mapping is usable; only the first firmware arg string is imported when present.

## `sources/bpf-next/arch/mips/generic/board-ocelot.its.S`
Purpose: FIT DTB packaging for Ocelot boards. Key symbols/config: bundles `ocelot_pcb123.dtb` and `ocelot_pcb120.dtb` with matching configurations. Integration: complements legacy detection or FIT/UHI boot flows with bundled DTBs.

## `sources/bpf-next/arch/mips/generic/board-ranchu.c`
Purpose: Ranchu virtual board descriptor with custom CPU counter calibration. Key symbols: `read_rtc_time()`, `ranchu_measure_hpt_freq()`, `ranchu_of_match[]`, `MIPS_MACHINE(ranchu)`. Dependencies/integration: finds the `google,goldfish-rtc` DT node, polls it for one second, and derives `mips_hpt_frequency` when the generic core asks the board to measure HPT rate. Risks/study: calibration is a busy-wait and intentionally rounds to a “stable” 10kHz multiple instead of using exact measured frequency.

## `sources/bpf-next/arch/mips/generic/board-realtek.c`
Purpose: generic-machine FDT fixup for Realtek RTL9302 that imports initrd info from firmware environment. Key symbols: `realtek_add_initrd()`, `realtek_fdt_fixups[]`, `realtek_fixup_fdt()`, `realtek_of_match[]`, `MIPS_MACHINE(realtek)`. Dependencies/integration: uses generic `fw_init_cmdline()` and `apply_mips_fdt_fixups()`, mutating `/chosen` with `linux,initrd-start/end`. Risks/study: fixed 16KB scratch DT buffer may constrain future fixups; only `u32` initrd properties are written.

## `sources/bpf-next/arch/mips/generic/board-sead3.c`
Purpose: legacy-board support for SEAD-3 with YAMON-based FDT fixups and counter calibration. Key symbols: `sead3_detect()`, `append_memory()`, `remove_gic()`, `sead3_fdt_fixups[]`, `sead3_fixup_fdt()`, `sead3_measure_hpt_freq()`, `MIPS_MACHINE(sead3)`. Dependencies/integration: detects board by revision register, appends memory/bootargs/serial info via `yamon-dt`, optionally removes the GIC DT node and rewires device interrupts to CPU interrupt controller, and measures HPT from a sampled status bit. Risks/study: FDT surgery is extensive and failure-prone; memory defaults to a static 384MB region map.

## `sources/bpf-next/arch/mips/generic/board-serval.its.S`
Purpose: FIT DTB packaging for the Serval board. Key symbols/config: bundles `serval_pcb105.dtb`; config `pcb105` references both `kernel` and `ramdisk`. Integration: image metadata only.

## `sources/bpf-next/arch/mips/generic/board-xilfpga.its.S`
Purpose: FIT DTB packaging for MIPSfpga/Xilfpga. Key symbols/config: `fdt-xilfpga` includes `boot/dts/xilfpga/nexys4ddr.dtb`; config `conf-xilfpga` selects it. Integration: DT bundling only.

## `sources/bpf-next/arch/mips/generic/init.c`
Purpose: core generic-MIPS boot path for FDT discovery, legacy machine detection, DT fixups, SMP registration, time init, and IRQ init. Key symbols: static `fdt`, `mach`, `mach_match_data`, `plat_get_fdt()`, `prom_init()`, `plat_mem_setup()`, `device_tree_init()`, `apply_mips_fdt_fixups()`, `plat_time_init()`, `arch_init_irq()`. Dependencies/integration: consumes UHI/appended/builtin DTs or legacy `MIPS_MACHINE` descriptors, applies board `fixup_fdt` callbacks, initializes cmdline via firmware helpers, picks CPS/vSMP/UP SMP ops, and calibrates timers from board callbacks or CPU clocks. Risks/study: `BUG_ON()` is used for missing FDT or unrecognized legacy machine; VEIC interrupt handling is only partially implemented elsewhere.

## `sources/bpf-next/arch/mips/generic/irq.c`
Purpose: generic helpers mapping CP0 interrupt sources to Linux IRQ numbers. Key symbols: `get_c0_fdc_int()`, `get_c0_perfcount_int()`, `get_c0_compare_int()`. Dependencies/integration: chooses between GIC-provided mappings, plain CPU IRQ base offsets, or `panic("Unimplemented!")` for VEIC in some cases; used by generic timer/perf/FDC users. Risks/study: VEIC paths for FDC/perf are explicitly not implemented.

## `sources/bpf-next/arch/mips/generic/proc.c`
Purpose: generic `get_system_type()` from device tree. Key symbols: global `system_type`, `get_system_type()`. Dependencies/integration: first returns pre-set `system_type`, otherwise falls back to DT `model` then first `compatible` string. Study note: this is the default proc/cpuinfo board string for generic DT machines.

## `sources/bpf-next/arch/mips/generic/vmlinux.its.S`
Purpose: generic FIT image skeleton for MIPS kernels. Key symbols/config: defines image `kernel` with load/entry/compression macros and a default config `conf-default`. Integration: board-specific `.its.S` fragments add FDT images/configs on top of this base. Study note: all addresses and compression settings are supplied by preprocessor macros.

## `sources/bpf-next/arch/mips/generic/yamon-dt.c`
Purpose: YAMON-driven DT fixups for bootargs, memory, and serial console configuration. Key symbols: `yamon_dt_append_cmdline()`, `gen_fdt_mem_array()`, `yamon_dt_append_memory()`, `yamon_dt_serial_config()`, `MAX_MEM_ARRAY_ENTRIES`. Dependencies/integration: reads firmware env via `fw_getenv()`, updates `/chosen` and `/memory`, and is used by SEAD3/legacy generic board paths. Risks/study: memory output is capped to two regions; the `modetty` parser does not visibly advance past parsed parity/stop-bit fields, so comma-separated formats deserve scrutiny.

## `sources/bpf-next/arch/mips/include/asm/Kbuild`
Purpose: declares generated and generic-exported MIPS headers. Key configuration: generates syscall table/unistd-number headers for `n32/n64/o32`; aliases several headers to generic versions (`kvm_para.h`, `mcs_spinlock.h`, `user.h`, etc.). Integration: build-system metadata for exported asm include layout.

## `sources/bpf-next/arch/mips/include/asm/abi.h`
Purpose: describes per-ABI signal-frame and VDSO operations. Key symbols: `struct mips_abi`, `setup_frame`, `setup_rt_frame`, `restart`, sigcontext offset fields, `vdso`. Dependencies/integration: used by signal delivery/restart logic and VDSO selection. Risks/study: offset fields must stay aligned with actual sigcontext layouts.

## `sources/bpf-next/arch/mips/include/asm/addrspace.h`
Purpose: core MIPS virtual/physical address-space macros for 32-bit and 64-bit kernels. Key symbols: `KSEGX`, `CPHYSADDR`, `XPHYSADDR`, `CKSEG0ADDR/CKSEG1ADDR`, `PHYS_TO_XKPHYS`, segment base constants. Dependencies/integration: heavily reused by board code, MMIO access, firmware trampolines, and barrier code. Risks/study: some macros intentionally truncate to 32-bit physical space while others preserve 64-bit values; callers must pick the right family.

## `sources/bpf-next/arch/mips/include/asm/amon.h`
Purpose: declares Arbitrary Monitor (AMON) CPU management hooks. Key symbols: `amon_cpu_avail()`, `amon_cpu_start()`. Integration: header-only contract for monitor-assisted SMP bring-up. Study note: no implementation or data structures are defined here.

## `sources/bpf-next/arch/mips/include/asm/arch_hweight.h`
Purpose: architecture-specific hweight/popcount helpers. Key symbols: `__arch_hweight32/16/8/64`. Dependencies/integration: uses compiler builtins when `ARCH_HAS_USABLE_BUILTIN_POPCOUNT`, otherwise falls back to generic bitops. Study note: 16/8-bit variants explicitly mask before counting.

## `sources/bpf-next/arch/mips/include/asm/asm-eva.h`
Purpose: macro layer abstracting normal vs EVA load/store/cache instruction encodings for both C inline-asm strings and assembler sources. Key symbols: `kernel_*` and `user_*` instruction macros, `__BUILD_EVA_INSN`. Dependencies/integration: included by `asm.h` and used by low-level copy/uaccess code. Risks/study: on 32-bit builds `ld/sd` macros intentionally collapse to word operations because true 64-bit ops are unavailable.

## `sources/bpf-next/arch/mips/include/asm/asm-offsets.h`
Purpose: exposes generated assembly offsets. Key symbol: single include of `<generated/asm-offsets.h>`. Integration: consumed by assembler macros and low-level assembly files.

## `sources/bpf-next/arch/mips/include/asm/asm-prototypes.h`
Purpose: assembler-visible/prototype aggregation for common low-level helpers. Key symbols: `clear_page_cpu()`, `copy_page_cpu()`, and included subsystem headers. Integration: central prototype header used by assembly/C boundary code. Study note: also pulls in `linux/uaccess.h` and MIPS-specific tracing/MMU headers.

## `sources/bpf-next/arch/mips/include/asm/asm.h`
Purpose: foundational MIPS assembly helper macros and ABI-size abstractions. Key symbols: `LEAF`, `NESTED`, `END`, `REG_*`, `LONG_*`, `PTR_*`, `MFC0/MTC0`, `SC_BEQZ`, `ASM_PANIC`, `ASM_PRINT`. Dependencies/integration: used by nearly all MIPS assembly; depends on ISA-level macros from `compiler.h` and EVA helpers. Risks/study: many macros encode delay-slot and ABI subtleties; `SC_BEQZ` changes for hardware/compiler errata.

## `sources/bpf-next/arch/mips/include/asm/asmmacro-32.h`
Purpose: 32-bit assembly macros for FPU save/restore and non-scratch register context save/restore. Key symbols: `fpu_save_single`, `fpu_restore_single`, `cpu_save_nonscratch`, `cpu_restore_nonscratch`. Dependencies/integration: relies on generated thread-structure offsets and 32-bit floating-point register layout. Study note: FPU helpers save only even registers in doubleword form for single-format mode.

## `sources/bpf-next/arch/mips/include/asm/asmmacro-64.h`
Purpose: 64-bit assembly macros for non-scratch register context save/restore. Key symbols: `cpu_save_nonscratch`, `cpu_restore_nonscratch`. Dependencies/integration: uses thread offsets with `LONG_S/LONG_L` abstractions. Study note: unlike the 32-bit variant, this header does not contain separate FPU macros.

## `sources/bpf-next/arch/mips/include/asm/asmmacro.h`
Purpose: large collection of shared assembly macros for IRQ state, FPU/MSA save/restore, encoded instructions, and toolchain fallbacks. Key symbols: `local_irq_enable/disable`, `fpu_save_double`, `fpu_restore_double`, many MSA helpers/macros, `_EXT`, `DMT/EMT/DVPE/EVPE/MFTR/MTTR`. Dependencies/integration: included by low-level exception/context-switch assembly and adapts behavior to CPU/toolchain feature configs. Risks/study: heavy feature branching means correctness depends on config/toolchain combinations; MSA fallback paths emit raw instruction encodings.

## `sources/bpf-next/arch/mips/include/asm/atomic.h`
Purpose: MIPS atomic integer operations built on LL/SC with IRQ-disabled fallbacks. Key symbols: `arch_atomic_*`, `arch_atomic64_*`, `ATOMIC_OP*` macro families, `arch_atomic_sub_if_positive()`. Dependencies/integration: relies on `kernel_uses_llsc`, `__SYNC(...)`, `SC_BEQZ`, and barrier helpers from `barrier.h`. Risks/study: ordering semantics vary between relaxed/mb wrappers; fallback path is correctness-first but much slower and IRQ-local.

## `sources/bpf-next/arch/mips/include/asm/barrier.h`
Purpose: MIPS memory/barrier and I/O ordering primitives. Key symbols: `__sync()`, `rmb()`, `wmb()`, `fast_iob()`, `mb()/iob()`, `smp_llsc_mb()`, `nudge_writes()`, `sync_ginv()`. Dependencies/integration: mixes `sync` instruction families, uncached reads from `CKSEG1`, optional `wbflush()`, and special-case CPU workarounds. Risks/study: I/O ordering is platform-sensitive (`IP28`, Octeon, write-buffered CPUs); LL/SC ordering helpers are config- and erratum-dependent.

## `sources/bpf-next/arch/mips/include/asm/bcache.h`
Purpose: abstraction for board-level secondary cache controls. Key symbols: `struct bcache_ops`, `bc_enable/disable`, `bc_wback_inv`, `bc_prefetch_*`, `indy_sc_init()`. Dependencies/integration: real operations exist only under `CONFIG_BOARD_SCACHE`; otherwise macros become no-ops and callers can remain generic. Study note: ARC PROM support explicitly uses these hooks around firmware calls.

## `sources/bpf-next/arch/mips/include/asm/bitops.h`
Purpose: atomic/non-atomic bit operations plus bit-scan helpers for MIPS. Key symbols: `set_bit`, `clear_bit`, `change_bit`, `test_and_*`, `xor_unlock_is_negative_byte`, `__fls`, `__ffs`, `fls`, `ffs`. Dependencies/integration: LL/SC paths use ISA-dependent `ins/ext` optimizations and fall back to slow helpers when LL/SC is unavailable; also integrates generic bitops layers. Risks/study: `__clear_bit_unlock` is only safe when no other CPU can modify other bits in the same word; ordering relies on LL/SC/barrier configuration.

## `sources/bpf-next/arch/mips/include/asm/bitrev.h`
Purpose: architecture-specific bit-reversal helpers using `bitswap`. Key symbols: `__arch_bitrev32/16/8`. Dependencies/integration: leverages `swab` helpers for 32/16-bit cases before `bitswap`. Study note: these are `__attribute_const__` inline building blocks for generic bitrev APIs.

## `sources/bpf-next/arch/mips/include/asm/bmips-spaces.h`
Purpose: BMIPS-specific virtual-space adjustment. Key symbol: `FIXADDR_TOP` forced to `0xff000000`. Integration: avoids overlap with the BMIPS3300 system base register region. Study note: this is a very narrow platform override.

## `sources/bpf-next/arch/mips/include/asm/bmips.h`
Purpose: BMIPS register definitions, SMP registration helpers, reset vectors, and ZSCM accessors. Key symbols: `BMIPS_GET_CBR()`, many `BMIPS_*` register offsets, `register_bmips_smp_ops()`, `bmips_read_zscm_reg()`, `bmips_write_zscm_reg()`. Dependencies/integration: ties CPU type detection to platform SMP ops and uses cache operations plus CP0 data registers for some MMIO-style accesses. Risks/study: helpers are deeply tied to Broadcom BMIPS implementation details and require exact cache/hazard sequencing.

## `sources/bpf-next/arch/mips/include/asm/bootinfo.h`
Purpose: central boot/firmware/platform state declarations and machine-ID definitions for MIPS. Key symbols: machine-type enums/macros, `mips_machtype`, `system_type`, `arcs_cmdline`, `fw_arg0..3`, `get_fdt()`, `plat_get_fdt()`, `plat_mem_setup()`, `prom_init()`. Dependencies/integration: shared by virtually every platform bring-up path; `get_fdt()` encodes the precedence of appended DTB, UHI-provided DTB, then builtin DTB. Risks/study: machine IDs are grouped by platform family rather than globally unique semantics; global firmware args are raw bootloader ABI state.

## `sources/bpf-next/arch/mips/include/asm/branch.h`
Purpose: branch/delay-slot and exception-EPC helpers. Key symbols: `delay_slot()`, `exception_epc()`, `compute_return_epc()`, `MIPS16e_compute_return_epc()`, `isBranchInstr()`, microMIPS constants. Dependencies/integration: used by exception handling, ptrace, and emulation code to recover control flow across MIPS32/microMIPS/MIPS16e formats. Risks/study: delay-slot handling is ISA-mode-sensitive and uses separate helper backends for 16-bit encodings.

## `sources/bpf-next/arch/mips/include/asm/break.h`
Purpose: internal kernel break-code definitions layered on top of UAPI break codes. Key symbols: `BRK_KDB`, `BRK_MEMU`, `BRK_KPROBE_BP`, `BRK_KPROBE_SSTEPBP`, `BRK_MULOVF`. Integration: consumed by debugging, emulation, and probing subsystems. Study note: header explicitly forbids direct inclusion of the UAPI file.

## `sources/bpf-next/arch/mips/include/asm/bug.h`
Purpose: architecture-specific `BUG()`/`BUG_ON()` implementation. Key symbols: inline `BUG()`, `__BUG_ON()`, `HAVE_ARCH_BUG`, `HAVE_ARCH_BUG_ON`. Dependencies/integration: uses `break BRK_BUG` or `tne` depending on ISA level, then falls back to generic bug infrastructure. Risks/study: `BUG_ON()` only gets the optimized trap form for ISA levels above MIPS I.

## `sources/bpf-next/arch/mips/include/asm/bugs.h`
Purpose: declarations for MIPS CPU bug-detection code and one small runtime accessor. Key symbols: `daddiu_bug`, `check_bugs*()`, `r4k_daddiu_bug()`. Dependencies/integration: `r4k_daddiu_bug()` is config-gated and warns if global bug state is still uninitialized. Study note: this header is mostly a control surface for architecture-specific bug probes elsewhere.

## `sources/bpf-next/arch/mips/include/asm/cache.h`
Purpose: cacheline constants and cache-init function declarations. Key symbols: `L1_CACHE_SHIFT`, `L1_CACHE_BYTES`, `cache_noop()`, `r3k_cache_init()`, `r4k_cache_init()`, `octeon_cache_init()`. Integration: basic cache geometry/types feed generic kernel allocation and cache initialization code. Study note: `__read_mostly` is redefined here as a section attribute alias.

## `sources/bpf-next/arch/mips/include/asm/cacheflush.h`
Purpose: public interface for MIPS cache-flush operations and dcache-dirty page tracking. Key symbols: `PG_dcache_dirty`, `flush_cache_*` function pointers, `flush_dcache_folio/page`, `flush_anon_page`, `flush_icache_range`, `copy_to_user_page`, `flush_kernel_vmap_range()`. Dependencies/integration: most operations are late-bound function pointers initialized by cache code; helpers branch on aliasing and I-cache/D-cache coherency CPU flags. Risks/study: semantics depend heavily on CPU features and platform cache initialization; dirty-folio tracking is architecture-private state in page flags.

## `sources/bpf-next/arch/mips/include/asm/cacheops.h`
Purpose: symbolic encodings for MIPS `cache` instruction operations across CPU families. Key symbols: `Cache_I/D/S/T`, `Index_*`, `Hit_*`, `Cache_Barrier`, Loongson- and R10k-specific op names. Integration: used by low-level cache-maintenance code and BMIPS helpers. Study note: this file is pure opcode taxonomy, not executable logic.

## `sources/bpf-next/arch/mips/include/asm/cachetype.h`
Purpose: trivial helper exposing whether the CPU D-cache aliases. Key symbol: `cpu_dcache_is_aliasing()`. Integration: thin wrapper over `cpu_has_dc_aliases` for generic code.

## `sources/bpf-next/arch/mips/include/asm/cdmm.h`
Purpose: API for MIPS CDMM devices/drivers and a small early-console hook. Key symbols: `struct mips_cdmm_device`, `struct mips_cdmm_driver`, `mips_cdmm_phys_base()`, `mips_cdmm_early_probe()`, registration helpers/macros, `setup_early_fdc_console()`. Dependencies/integration: defines the driver-model contract for CDMM bus users. Risks/study: platforms must provide a valid 32KB-aligned CDMM physical base if bootloader setup is absent.

## `sources/bpf-next/arch/mips/include/asm/cevt-r4k.h`
Purpose: declarations for the common R4k-style clockevent implementation. Key symbols: `mips_clockevent_device`, `mips_event_handler()`, `c0_compare_int_usable()`, `c0_compare_interrupt()`, `cp0_timer_irq_installed`. Integration: consumed by timer code when wiring CP0 compare interrupts.

## `sources/bpf-next/arch/mips/include/asm/checksum.h`
Purpose: MIPS checksum API, either generic or optimized custom implementation. Key symbols: `csum_partial`, user-copy checksum helpers, `csum_fold`, `ip_fast_csum`, `csum_tcpudp_nofold`, `csum_ipv6_magic`. Dependencies/integration: combines generic access checking with MIPS-specific inline arithmetic/assembly; networking stack consumes these primitives. Risks/study: custom path has many 32/64-bit and endian-sensitive branches; user-copy helpers return zero on access failure.

## `sources/bpf-next/arch/mips/include/asm/clocksource.h`
Purpose: tiny wrapper exporting MIPS VDSO clocksource definitions. Key dependency: includes `asm/vdso/clocksource.h`. Integration: keeps arch include paths stable for clocksource consumers.

## `sources/bpf-next/arch/mips/include/asm/cmp.h`
Purpose: placeholder header for CMP multitasking definitions. Key content: forward declaration of `struct task_struct`. Integration: compatibility include for code that only needs the type name. Study note: no functional API exists here yet.

## `sources/bpf-next/arch/mips/include/asm/cmpxchg.h`
Purpose: architecture `xchg`/`cmpxchg` implementation using LL/SC, with fallbacks and 64-bit emulation support on 32-bit SMP. Key symbols: `arch_xchg`, `arch_cmpxchg`, `arch_cmpxchg64`, `__xchg_asm`, `__cmpxchg_asm`, bad-pointer/error stubs. Dependencies/integration: depends on LL/SC barriers, CPU feature checks, and raw local IRQ save/restore for fallback/emulation paths. Risks/study: the 32-bit SMP `cmpxchg64` path temporarily disables interrupts to keep paired 32-bit halves coherent across the inline assembly sequence.

## `sources/bpf-next/arch/mips/include/asm/compat-signal.h`
Purpose: helpers converting between native and compat signal-set layouts. Key symbols: `__copy_conv_sigset_to_user()`, `__copy_conv_sigset_from_user()`. Dependencies/integration: uses `put_compat_sigset()` / `get_compat_sigset()` and compile-time size assertions. Study note: assumes `_NSIG_WORDS == 2`.

## `sources/bpf-next/arch/mips/include/asm/compat.h`
Purpose: MIPS 32-bit compatibility ABI types, structs, and helpers. Key symbols: compat uid/gid/stat/statfs/ipc structs, `compat_stack_t`, `is_compat_task()`, `_COMPAT_NSIG`, `COMPAT_UTS_MACHINE`. Dependencies/integration: used by compat syscalls, signal code, IPC, and stat translation. Risks/study: MIPS has a nonstandard `compat_sigaltstack` field order, called out explicitly.

## `sources/bpf-next/arch/mips/include/asm/compiler.h`
Purpose: MIPS compiler/ISA glue macros and workarounds. Key symbols: `barrier_before_unreachable()`, `GCC_OFF_SMALL_ASM()`, `MIPS_ISA_LEVEL`, `MIPS_ISA_ARCH_LEVEL`. Dependencies/integration: referenced by assembly, bitops, cmpxchg, atomics, and low-level inline asm to pick correct ISA strings and prevent GCC reordering bugs. Study note: comments document a specific historical GCC unreachable/delay-slot issue that motivates the `.insn` barrier.

## `sources/bpf-next/arch/mips/include/asm/cop2.h`
Purpose: COP2 presence/save/restore abstraction plus notifier registration for CU2 exceptions/ops. Key symbols: `cop2_present`, `cop2_lazy_restore`, `cop2_save/restore`, `enum cu2_ops`, `register_cu2_notifier()`, `cu2_notifier()`. Dependencies/integration: behavior changes sharply for Octeon and Loongson64, and otherwise compiles to no-ops. Risks/study: callers must respect that COP2 management is platform/CPU-specific and may be lazy-restored or absent entirely.
