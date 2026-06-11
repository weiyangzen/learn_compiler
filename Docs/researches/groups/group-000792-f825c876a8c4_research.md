## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_ohci.c`
Purpose: virtualizes CS5536 OHCI PCI config-space accesses onto chipset MSRs. Key entry points are `pci_ohci_write_reg()` and `pci_ohci_read_reg()`, handling command/status bits, BAR0 probing/programming, and interrupt routing via `_rdmsr/_wrmsr` plus `USB_MSR_REG`, `GLIU_MSR_REG`, and `DIVIL_MSR_REG` macros. Integration role is as the OHCI function backend selected by the CS5536 PCI VSM layer; main risk is that BAR and interrupt programming are highly register-layout-specific, with magic masks/bit shifts that would be easy to break during refactors.

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_pci.c`
Purpose: central dispatcher for CS5536 virtual PCI config reads/writes. It defines function-number enums and `vsm_conf_write[]`/`vsm_conf_read[]` tables mapping PCI functions to per-device handlers like `pci_ohci_*`, validates function/reg alignment in `cs5536_pci_conf_{read4,write4}()`, and returns `0xffffffff` for reads past `0x100`. Integration role is glue between generic PCI config operations and CS5536 device-specific MSR emulation; study note: behavior is intentionally 32-bit and aligned-only.

## `sources/bpf-next/arch/mips/loongson2ef/common/env.c`
Purpose: populates early platform environment such as `cpu_clock_freq`, `memsize`, and `highmemsize` from firmware. `prom_init_env()` uses `fw_getenvl()` and falls back to CPU-revision-based default clocks when firmware lacks `cpuclock`; `cpu_clock_freq` is exported. Risk: fallback frequencies are hardcoded and coarse, so wrong firmware data or new revisions could silently mis-tune timers.

## `sources/bpf-next/arch/mips/loongson2ef/common/init.c`
Purpose: early platform bring-up for Loongson2EF common code. `prom_init()` wires firmware command line, machine type, environment, I/O base mapping, memory discovery, UART setup, and installs an NMI vector via `mips_nmi_setup()`, with optional address-window config `ioremap`. Integration role is the architecture entry point before board-specific code; risk is heavy dependence on ordering of early init side effects.

## `sources/bpf-next/arch/mips/loongson2ef/common/irq.c`
Purpose: common interrupt dispatch/bootstrap. `bonito_irqdispatch()` masks DMA-completion quirks and dispatches the first pending Bonito IRQ, `plat_irq_dispatch()` delegates CPU pending bits to `mach_irq_dispatch()`, and `arch_init_irq()` clears masks/BEV and defers to board IRQ init. Study note: only the first set bit is serviced per entry, so interrupt prioritization is implicit in `__ffs`.

## `sources/bpf-next/arch/mips/loongson2ef/common/machtype.c`
Purpose: resolves `mips_machtype` and exposes a user-facing machine string table. `prom_init_machtype()` defaults to `LOONGSON_MACHTYPE`, optionally parses `machtype=` from `arcs_cmdline`, and matches substrings against `system_types[]`; `mach_prom_init_machtype()` is a weak board hook. Risk: substring matching and fixed `MACHTYPE_LEN` make parsing simple but potentially ambiguous or truncation-prone.

## `sources/bpf-next/arch/mips/loongson2ef/common/mem.c`
Purpose: registers RAM with `memblock` and optionally programs CPU address windows. `prom_init_memory()` adds low memory from `memsize`, computes an address-window size from `memsize + highmemsize` when `CONFIG_CPU_SUPPORTS_ADDRWINCFG`, and adds highmem on 64-bit builds. Integration role is early physical memory discovery; risk lies in bit-size calculation using `fls/ffs`, which is compact but easy to misread.

## `sources/bpf-next/arch/mips/loongson2ef/common/pci.c`
Purpose: defines the Loongson2EF PCI host controller resources and programs CPU<->PCI mapping windows. `setup_pcimap()` writes multiple `LOONGSON_PCI*` and optional `ADDRWIN` registers, while `loongson2ef_pcibios_init()` sets `PCIBIOS_MIN_IO`, points `io_map_base` at `mips_io_port_base`, and registers the controller. Risks are almost entirely hardware-coupling and magic constants for windows, DMA, and arbiter behavior.

## `sources/bpf-next/arch/mips/loongson2ef/common/platform.c`
Purpose: conditionally registers a `loongson2_cpufreq` platform device. `loongson2_cpufreq_init()` checks `current_cpu_data.processor_id` against `PRID_REV_LOONGSON2F` and returns `-ENODEV` for older chips. Integration role is minimal device instantiation gated by CPU revision.

## `sources/bpf-next/arch/mips/loongson2ef/common/pm.c`
Purpose: common suspend plumbing for Loongson2EF. It snapshots and masks MIPS, i8259, and Bonito interrupt state in `arch_suspend_disable_irqs()`/`arch_suspend_enable_irqs()`, provides weak wakeup hooks, and implements wait-mode suspend in `loongson_suspend_enter()` by clearing chipcfg bits and polling `wakeup_loongson()`. Risk: suspend correctness depends on board overrides and direct MMIO/MSR semantics, with little abstraction.

## `sources/bpf-next/arch/mips/loongson2ef/common/reset.c`
Purpose: generic reboot/poweroff/halt wiring for Loongson2EF. `loongson_reboot()` jumps to `LOONGSON_BOOT_BASE` (with an alternate assembly path under `CONFIG_CPU_JUMP_WORKAROUNDS`), while init registers `_machine_restart`, `_machine_halt`, and `pm_power_off`. Integration role is generic reset entry that defers board-specific preparation to `mach_prepare_reboot()`/`mach_prepare_shutdown()`.

## `sources/bpf-next/arch/mips/loongson2ef/common/rtc.c`
Purpose: registers the legacy RTC as a `rtc_cmos` platform device. It exposes I/O and IRQ resources built from `RTC_PORT()` and `RTC_IRQ`, then registers at `device_initcall()` time. Straightforward integration glue with low risk.

## `sources/bpf-next/arch/mips/loongson2ef/common/serial.c`
Purpose: machine-type-dependent 8250 UART platform registration. `uart8250_data[]` selects either port-I/O or MMIO templates per `mips_machtype`, `serial_init()` patches `mapbase/membase` or `iobase` from `loongson_uart_base`, null-terminates the port table, and registers `serial8250`. Risk: correct UART behavior depends on earlier `prom_init_loongson_uart_base()` and exact machine typing.

## `sources/bpf-next/arch/mips/loongson2ef/common/setup.c`
Purpose: installs a Loongson-specific write-buffer flush routine and kicks PCI BIOS setup. `wbflush_loongson()` is a small inline-asm `sync`, exported via `__wbflush`, and `plat_mem_setup()` calls `loongson2ef_pcibios_init()`. Integration role is tiny but architecture-critical for ordering-sensitive MMIO code.

## `sources/bpf-next/arch/mips/loongson2ef/common/time.c`
Purpose: initializes timer frequency and persistent clock support. `plat_time_init()` sets `mips_hpt_frequency = cpu_clock_freq / 2` and programs the CS5536 MFGPT timer via `setup_mfgpt0_timer()`, while `read_persistent_clock64()` reads CMOS time. Risk is that all timer calibration hinges on `cpu_clock_freq` being set correctly earlier.

## `sources/bpf-next/arch/mips/loongson2ef/common/uart_base.c`
Purpose: chooses the physical UART base per machine type and sets up early printk. `prom_init_loongson_uart_base()` maps board models to either PCI I/O legacy ports or LPC serial, computes uncached `_loongson_uart_base`, exports both globals, and calls `setup_8250_early_printk_port()`. Study note: this is the bridge between machine detection and later `serial.c` runtime registration.

## `sources/bpf-next/arch/mips/loongson2ef/fuloong-2e/Makefile`
Purpose: build manifest for the Fuloong-2E board subset. It always links `irq.o`, `reset.o`, and `dma.o`, so those files are the board-specific overrides layered atop common Loongson2EF code.

## `sources/bpf-next/arch/mips/loongson2ef/fuloong-2e/dma.c`
Purpose: board DMA address translation hooks. `phys_to_dma()` ORs `0x80000000`, and `dma_to_phys()` masks it back off. Integration role is direct platform override for `dma-direct`; risk is that the mapping assumes a fixed 31-bit aliasing scheme.

## `sources/bpf-next/arch/mips/loongson2ef/fuloong-2e/irq.c`
Purpose: Fuloong-2E first-level IRQ routing. `mach_irq_dispatch()` maps CPU pending bits to timer, perf overflow ignore, i8259, or Bonito handlers; `mach_init_irq()` sets trigger modes, initializes CPU/i8259/Bonito controllers, and installs cascade IRQs on IP2/IP5. Study note: unlike common code, this file defines the board’s pending-bit topology.

## `sources/bpf-next/arch/mips/loongson2ef/fuloong-2e/reset.c`
Purpose: board-specific reboot preparation. `mach_prepare_reboot()` pulses bit 2 of `LOONGSON_GENCFG`; shutdown hook is empty. Integration role is to supply the weak/common reset layer with board electrical sequencing.

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/Makefile`
Purpose: build manifest for Lemote Loongson2F-family boards. It always links clock, machine-type, IRQ, reset, DMA, and embedded-controller support, and conditionally adds `pm.o` under `CONFIG_SUSPEND`, showing suspend is board-specific here.

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/clock.c`
Purpose: cpufreq throttling table and setter for Loongson2F. `loongson2_clockmod_table[]` enumerates duty-cycle based frequency entries and `loongson2_cpu_set_rate()` matches `rate_khz` then rewrites low chipcfg bits. Risk: frequencies are table-driven but actual programmed values are opaque `(driver_data - 1)` encodings.

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/dma.c`
Purpose: Loongson2F-family DMA translation. `phys_to_dma()` still ORs `0x80000000`, but `dma_to_phys()` preserves addresses above `0x8fffffff` and otherwise masks to `0x0fffffff`, unlike 2E. Study note: this asymmetry hints at broader DMA window handling on 2F.

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/ec_kb3310b.c`
Purpose: low-level accessors for the KB3310B embedded controller used on netbooks/laptops. It exports indexed register reads/writes (`ec_read`, `ec_write`) protected by spinlocks, plus command/event helpers (`ec_query_seq`, `ec_query_event_num`, `ec_get_event_num`) using legacy I/O ports and delays. Risks: EC protocol timing is polling-based with hardcoded delays/timeouts, so failures surface as boot/runtime flakiness rather than structured errors.

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/ec_kb3310b.h`
Purpose: public EC ABI for the board code. It declares exported helpers, SCI hook type `sci_handler`, port definitions, command codes, and a large register/bitfield catalog for temperature, fan, battery, lid, LEDs, USB, camera, WLAN, and SCI events. Integration role is central shared hardware contract; study note: many other board behaviors are impossible to read without this symbol map.

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/irq.c`
Purpose: IRQ topology for Lemote 2F-family boards. It provides `mach_i8259_irq()` as a custom ISR-based PIC query workaround, dispatches CPU IP7/IP6/IP3/IP2 to timer/Bonito/UART/South-Bridge, and initializes polarity/edge bits plus cascade IRQ registrations. Risk: the custom PIC read path is there because generic `i8259_irq()` hangs the kernel, so this file encodes a hardware-specific workaround that must not be “simplified.”

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/machtype.c`
Purpose: board-family-specific fallback machine detection from PMON firmware strings. `mach_prom_init_machtype()` parses `PMON_VER=LM*`, assigns a machine enum, and appends a synthesized `machtype=` string to `arcs_cmdline`. Risk: it mutates the command line buffer in place with `strcat`, so buffer sizing and repeated invocation would matter.

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/pm.c`
Purpose: suspend wakeup policy for 2F laptops/netbooks. It enables keyboard/SCI wake sources in `setup_wakeup_events()`, interprets EC SCI events and lid-open state in `wakeup_loongson()`, exports `yeeloong_report_lid_status`, and weakly disables/enables MFGPT around suspend. Risks are race/timing-related: EC queries happen during resume path, and lid reporting is deferred through delayed work because timekeeping is suspended.

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/reset.c`
Purpose: board-family-specific reboot and shutdown sequencing. It includes chip-speed reset prep, CS5536 south-bridge reset for boxes, EC-triggered reset/shutdown for laptops, and GPIO-based shutdown for YeeLoong, selected by `mips_machtype`. Integration role is the concrete implementation behind common reset hooks; risk is large dependence on magic I/O ports, MSRs, and per-model behavior.

## `sources/bpf-next/arch/mips/loongson32/Kconfig`
Purpose: adds `BUILTIN_DTB_NAME` for Loongson32 when `BUILTIN_DTB` is enabled. Configuration relevance is limited but important for selecting the in-kernel DTS basename under `arch/mips/boot/dts/loongson`.

## `sources/bpf-next/arch/mips/loongson32/Makefile`
Purpose: placeholder Makefile with only the SPDX header. No objects are listed in this subset, so its role is structural rather than behavioral.

## `sources/bpf-next/arch/mips/loongson64/Kconfig`
Purpose: declares `CONFIG_RS780_HPET`, a currently `BROKEN` option selecting `MIPS_EXTERNAL_TIMER` for RS780/SBX00 HPET support. Integration note: this directly gates inclusion of `hpet.o` and changes timer initialization paths.

## `sources/bpf-next/arch/mips/loongson64/Makefile`
Purpose: build manifest for Loongson-64 support. It always includes core bring-up pieces (`dma`, `setup`, `init`, `env`, `time`, `reset`, etc.) behind `CONFIG_MACH_LOONGSON64`, and conditionally layers SMP, NUMA, HPET, suspend, PCI quirks, CPUCFG emulation, and sysfs board info.

## `sources/bpf-next/arch/mips/loongson64/boardinfo.c`
Purpose: exposes firmware board/BIOS strings in sysfs. `boardinfo_show()` formats manufacturer/name/vendor/version/date from `eboard`, `einter`, and `especial`, and `boardinfo_init()` creates `/sys/firmware/lefi/boardinfo`. Risk: it assumes those firmware-derived pointers are valid and string-like.

## `sources/bpf-next/arch/mips/loongson64/cop2-ex.c`
Purpose: installs a COP2 exception notifier implementing Loongson-specific unaligned memory/FPR/GPR load/store semantics and FPU enable-on-demand. `loongson_cu2_call()` handles `CU2_EXCEPTION`, `LWC2/SWC2/LDC2/SDC2` variants, touches thread FPU ownership, computes return EPC, and signals `SIGSEGV`/`SIGBUS` when appropriate. Integration role is ABI-sensitive instruction emulation; risk is high because it mixes exception recovery, instruction decode unions, and direct user access/fixup behavior.

## `sources/bpf-next/arch/mips/loongson64/cpucfg-emul.c`
Purpose: synthesizes Loongson CPUCFG feature words for older CPUs lacking native `CPUCFG`. It probes processor IDs, config registers, UCA availability, and ASE/options bits, then populates `cpuinfo_mips.loongson3_cpucfg_data[]` and sets `HWCAP_LOONGSON_CPUCFG`. Study note: this is compatibility infrastructure for userspace-visible feature discovery, so incorrect bit synthesis would leak into ABI.

## `sources/bpf-next/arch/mips/loongson64/dma.c`
Purpose: Loongson-64 DMA/node-ID address translation plus SWIOTLB setup. `phys_to_dma()` and `dma_to_phys()` encode/decode NUMA node bits using `node_id_offset`, and `plat_swiotlb_setup()` force-initializes SWIOTLB verbosely. Risk: correctness depends on `node_id_offset` being set by early bridge-specific config.

## `sources/bpf-next/arch/mips/loongson64/env.c`
Purpose: main firmware-environment parser for Loongson64, supporting both DTB boot and LEFI firmware tables. It fills global firmware pointers (`eboard`, `einter`, `especial`, `loongson_memmap`), system topology/workaround fields in `loongson_sysconf`, built-in DTB selection, bridge-type detection via host bridge PCI ID, and FDT UART clock fixups through `libfdt`. Integration role is foundational; risks include deep reliance on firmware structure offsets, hardcoded bridge/CPU mappings, and in-place FDT mutation inside a 16 KiB scratch buffer.

## `sources/bpf-next/arch/mips/loongson64/hpet.c`
Purpose: HPET clockevent/clocksource driver for RS780-class systems. It directly configures SMBUS/HPET MMIO registers, implements periodic/oneshot/shutdown callbacks, registers a per-CPU `clock_event_device`, and exposes a 32-bit HPET clocksource with suspend/resume hooks. Risk is explicitly high: Kconfig marks it broken, and the file itself notes dangerous pre-PCI-init setup hacks.

## `sources/bpf-next/arch/mips/loongson64/init.c`
Purpose: early Loongson64 architecture init, including firmware-mode selection, memory init, early serial, IRQ-domain prep, and bridge-specific early config. It sets `node_id_offset` via `ls7a_early_config`/`rs780e_early_config`/`virtual_early_config`, parses LEFI memory maps in `szmem()`, maps legacy ISA I/O into Logic PIO, and registers `loongson3_smp_ops`. Study note: this file is the central sequencing point tying together `env.c`, NUMA, DTB, and IRQ initialization.

## `sources/bpf-next/arch/mips/loongson64/numa.c`
Purpose: NUMA discovery and memblock/node topology setup for Loongson64. It initializes node masks/distances, reserves kernel/GPU/low memory ranges, maps CPUs to nodes with `__node_cpumask`, and exports `pcibus_to_node()` as always node 0. Risk: topology is derived from firmware counts and fixed formulas (`cores_per_node/package`), so bad firmware or new packaging models would misplace CPUs/memory.

## `sources/bpf-next/arch/mips/loongson64/pm.c`
Purpose: suspend-to-firmware support for LEFI systems. `lefi_pm_enter()` calls the assembly helper `loongson_lefi_sleep()` with firmware suspend address, and `loongson_pm_init()` installs the suspend ops only for `LOONGSON_LEFI`. Integration role is intentionally small and firmware-mediated.

## `sources/bpf-next/arch/mips/loongson64/reset.c`
Purpose: firmware-based restart/poweroff registration plus kexec/kdump argument staging. It registers sys-off handlers using `loongson_sysconf.{restart_addr,poweroff_addr}` and, under `CONFIG_KEXEC_CORE`, prepares argv/envp buffers, fixes `fw_arg1`, and sets machine kexec/crash hooks. Risk: kexec paths assume fixed safe physical addresses and bootloader-like argument layout, making them ABI-sensitive.

## `sources/bpf-next/arch/mips/loongson64/setup.c`
Purpose: final DT handoff into generic architecture setup. It stores `loongson_fdt_blob` globally and calls `__dt_setup_arch()` from `plat_mem_setup()` when a blob is present. Integration role is thin but critical for DT-booted systems.

## `sources/bpf-next/arch/mips/loongson64/sleeper.S`
Purpose: LEFI firmware sleep trampoline in assembly. `loongson_lefi_sleep` saves suspend context (`SUSPEND_SAVE`), calls firmware with wake label and stack pointer, then reinitializes SMP state and restores registers on resume. Study note: this is the lowest-level resume ABI boundary for LEFI suspend.

## `sources/bpf-next/arch/mips/loongson64/smp.c`
Purpose: SMP, IPI, secondary boot, and hotplug support for Loongson-3 systems. It supports both CSR-based and legacy mailbox/IPI hardware, builds logical/physical CPU maps, starts secondaries by writing mailbox startup args, handles SMP IPIs, and contains multiple `play_dead` implementations plus clock gating for CPU hotplug. Risk is very high: this file encodes hardware mailboxes, uncached hotplug loops, firmware-visible boot mailboxes, and per-revision behavior.

## `sources/bpf-next/arch/mips/loongson64/smp.h`
Purpose: shared constants for Loongson-3 SMP mailbox/IPI MMIO layout. It defines `smp_group[]` bases, per-core offsets, and register offsets like `STATUS0`, `SET0`, `CLEAR0`, and `BUF`. Integration role is purely structural but heavily used by `smp.c`.

## `sources/bpf-next/arch/mips/loongson64/time.c`
Purpose: timer frequency setup for Loongson64, with DT clock lookup when booted via FDT. `plat_time_init()` optionally calls `of_clk_init()` and `of_clk_get()` for CPU0, sets `cpu_clock_freq` and `mips_hpt_frequency`, and conditionally starts HPET. Risk: DT-boot failures here would leave the platform without a valid CPU clock rate.

## `sources/bpf-next/arch/mips/loongson64/vbios_quirk.c`
Purpose: PCI fixup for shadowed ATI VGA ROMs provided by firmware. `pci_fixup_video()` rewrites `PCI_ROM_RESOURCE` from `loongson_sysconf.vgabios_addr` when the device ROM BAR is empty, then declares a class-header fixup for ATI VGA device `0x9615`. Integration role is PCI resource correction for firmware-provided VBIOS.

## `sources/bpf-next/arch/mips/math-emu/Makefile`
Purpose: build manifest for MIPS software FPU emulation. It groups core emulator objects (`cp1emu.o`, IEEE helpers, dp/sp arithmetic, delay-slot emulation) and puts some helpers in `lib-y`, with optional debugfs support via `me-debugfs.o`. Study note: the split shows which files are linked as core emulator versus reusable math helper library.

## `sources/bpf-next/arch/mips/math-emu/cp1emu.c`
Purpose: full MIPS COP1/FPU instruction emulator, including branch-delay behavior, microMIPS translation, register-format handling, memory ops, arithmetic/conversion ops, COP1X, and exception signaling. Important symbols include `microMIPS32_to_MIPS32()`, `isBranchInstr()`, `cop1Emulate()`, `fpu_emu()`, `fpux_emu()`, and `fpu_emulator_cop1Handler()`, with heavy dependence on `ieee754*` helpers, FPU thread state, and instruction decode unions. This is a core ABI component for no-FPU and assistive-FPU execution; main risks are extreme complexity, architecture-version conditionals, and subtle delay-slot/ISA-mode correctness.

## `sources/bpf-next/arch/mips/math-emu/dp_2008class.c`
Purpose: implements IEEE-754-2008 `CLASS.D`, returning a 10-bit class mask for one double. It decodes sign/class via `EXPLODEXDP` and maps SNAN/QNAN/INF/NORM/DNORM/ZERO to bit positions, logging unexpected classes. Integration role is as a helper for R6 `fclass` emulation.

## `sources/bpf-next/arch/mips/math-emu/dp_add.c`
Purpose: software double-precision addition with IEEE class handling, denormal normalization, guard/round/sticky alignment, and final formatting through `ieee754dp_format()`. It depends on the `ieee754dp.h` macro framework (`COMPXDP`, `FLUSHXDP`, `XDPSRS`, etc.). Study note: NaN/INF/ZERO cases are handled first, then normalized arithmetic begins.

## `sources/bpf-next/arch/mips/math-emu/dp_cmp.c`
Purpose: double-precision compare helper used by branch/compare emulation. It handles NaN signaling rules via `sig`, normalizes ordering by sign-bit transforms on raw `bits`, and tests requested comparison masks (`IEEE754_CLT/CEQ/CGT/CUN`). Risk: compare semantics are ABI-visible because they drive condition-code results and exceptions.

## `sources/bpf-next/arch/mips/math-emu/dp_div.c`
Purpose: software double-precision divide. It handles special classes, raises divide-by-zero/invalid where needed, then performs restoring division over mantissas and normalizes the quotient before `ieee754dp_format()`. Study note: the quotient keeps a sticky remainder bit to preserve correct rounding.

## `sources/bpf-next/arch/mips/math-emu/dp_fint.c`
Purpose: converts signed 32-bit integers to double precision. Fast paths cover `0`, `±1`, and `±10`; general logic normalizes the magnitude and builds the result without needing rounding/overflow handling. Integration role is conversion support for `fcvt.d.w`-style emulation.

## `sources/bpf-next/arch/mips/math-emu/dp_flong.c`
Purpose: converts signed 64-bit integers to double precision. It shares the `fint` structure but includes extended normalization and sticky-right-shift logic for large magnitudes before `ieee754dp_format()`. Risk: edge handling for `INT64_MIN` and rounding space is hand-rolled.

## `sources/bpf-next/arch/mips/math-emu/dp_fmax.c`
Purpose: implements IEEE-754-2008 `MAX.D` and `MAXA.D`. It carefully prioritizes signaling NaNs, prefers numeric operands over quiet NaNs, then compares sign/exponent/mantissa (or absolute magnitude for `fmaxa`) to choose the result. Integration role is R6 scalar min/max support.

## `sources/bpf-next/arch/mips/math-emu/dp_fmin.c`
Purpose: implements IEEE-754-2008 `MIN.D` and `MINA.D`. Structure mirrors `dp_fmax.c` but selects minimum or minimum-magnitude results, preserving signed-zero semantics. Study note: paired reading with `dp_fmax.c` helps verify the intended tie/sign rules.

## `sources/bpf-next/arch/mips/math-emu/dp_fsp.c`
Purpose: converts single-precision values to double precision. It maps NaN/INF/ZERO directly, normalizes denormals, and widens the mantissa without rounding because SP fits exactly in DP. Integration role is the `fcvt.d.s` helper.

## `sources/bpf-next/arch/mips/math-emu/dp_maddf.c`
Purpose: fused multiply-add/subtract family for doubles, backing both classic and 2008-style ops. `_dp_maddf()` handles NaN/infinity/zero corner cases, performs a 128-bit product, aligns/adds with the addend, then rounds via `ieee754dp_format()`; wrappers expose `maddf`, `msubf`, `madd`, `msub`, `nmadd`, `nmsub`. Risk: this is numerically and bit-width complex, so it is a prime area for subtle regressions.

## `sources/bpf-next/arch/mips/math-emu/dp_mul.c`
Purpose: software double-precision multiply. It handles IEEE special classes, multiplies 64-bit shifted mantissas into a sticky high-word result, normalizes depending on the top bit, and formats the result. Integration role is one of the core arithmetic primitives used broadly by the emulator.

## `sources/bpf-next/arch/mips/math-emu/dp_rint.c`
Purpose: rounds a double to an integral double according to current rounding mode. It computes residue/round/sticky/odd, updates `IEEE754_INEXACT` when needed, converts through `ieee754dp_flong()`, and restores sign. Study note: unlike `tint/tlong`, this stays in floating-point format.

## `sources/bpf-next/arch/mips/math-emu/dp_simple.c`
Purpose: implements `neg` and `abs` for doubles. In 2008 mode it flips/clears the sign bit directly; otherwise it falls back to subtraction/addition under temporary rounding-mode changes. Risk: behavior intentionally differs based on `ieee754_csr.abs2008`.

## `sources/bpf-next/arch/mips/math-emu/dp_sqrt.c`
Purpose: software double-precision square root using table-seeded approximation plus iterative refinement. It handles special classes, rescales exponents to avoid overflow/underflow, uses Heron-style steps, and finishes with explicit rounding correction. Integration role is high-cost but precise emulation of `sqrt.d`.

## `sources/bpf-next/arch/mips/math-emu/dp_sub.c`
Purpose: software double-precision subtraction. It mirrors `dp_add.c` but flips `y`’s sign after special-case handling, aligns mantissas with sticky shifts, and normalizes the result. Study note: signed-zero behavior depends on rounding mode when cancellation yields zero.

## `sources/bpf-next/arch/mips/math-emu/dp_tint.c`
Purpose: converts double precision to signed 32-bit integer with IEEE exception semantics. It handles NaN/INF/overflow, performs rounding according to `ieee754_csr.rm`, and raises `INEXACT` or `INVALID_OPERATION` as needed. Integration role is helper for `cvt.w.d` and related ops.

## `sources/bpf-next/arch/mips/math-emu/dp_tlong.c`
Purpose: converts double precision to signed 64-bit integer. Logic parallels `dp_tint.c` but with 64-bit range checks and the `INT64_MIN` corner case. Risk: shifting/rounding paths are delicate because `xe` may be negative and 64-bit shift edge cases are explicitly worked around.
