## `sources/bpf-next/arch/m68k/bvme6000/config.c`
Board bring-up for BVME4000/6000: bootinfo parsing, model string, reset path, IRQ/timer setup, clocksource, and raw RTC read/write. Key symbols are `config_bvme6000()`, `bvme6000_sched_init()`, `bvme6000_read_clk()`, `bvme6000_hwclk()`, and machine hooks like `mach_sched_init`/`mach_reset`; it depends on BVME PIT/RTC register layouts from `bvme6000hw.h`, VME boot tags, IRQ APIs, and m68k vector support. Integration role is early machine registration plus timer/clocksource installation and abort-button IRQ handling; risks are heavy reliance on polling/MMIO timing, infinite-loop watchdog reset, fragile clock rollover heuristics, and duplicated RTC access logic also present in `rtc.c`.

## `sources/bpf-next/arch/m68k/bvme6000/rtc.c`
Minimal miscdevice RTC driver exposing `RTC_RD_TIME` and `RTC_SET_TIME` for the BVME6000 DP8570A-compatible clock. Important pieces are `rtc_ioctl()`, single-open gating via `rtc_status`, BCD conversions, privilege check with `CAP_SYS_ADMIN`, and `rtc_DP8570A_init()` guarded by `MACH_IS_BVME6000`; it depends on the same BVME RTC MMIO block as `config.c`, miscdevice/RTC uAPI, and user copy helpers. Integration is userspace RTC access after platform init; risks are code duplication with `bvme6000_hwclk()`, no module exit path, and date validation limited to the visible Gregorian range logic.

## `sources/bpf-next/arch/m68k/coldfire/Makefile`
Build map for the ColdFire m68k sub-arch. It selects SoC- and board-specific objects through `CONFIG_*`, enables optional timer backends (`pit.o`, `timers.o`, `sltimers.o`), PCI, GPIO, and startup assembly, and injects `DEBUGGER_COMPATIBLE_CACHE` into assembler when `CONFIG_FULLDEBUG` is set. Integration role is purely Kbuild dispatch; study it first to understand which platform file, interrupt controller, and timer implementation are active for a given config.

## `sources/bpf-next/arch/m68k/coldfire/amcore.c`
Board file for Sysam AMCORE: registers a DM9000 NIC, physmap NOR flash partitions, an RTC platform device, and I2C board info for a `ds1338`. Key symbols are the `dm9000_resources`, `flash_device`, `amcore_i2c_info`, and `init_amcore()` with `arch_initcall`; it depends on platform-device registration, MTD physmap, I2C board registration, and `mcf_autovector()` for NIC IRQ prep. Integration is board-specific device population on top of generic ColdFire core support; risks are fixed physical addresses/IRQ numbers and direct pre-init interrupt policy outside any discoverable DT/pinctrl model.

## `sources/bpf-next/arch/m68k/coldfire/cache.c`
Optional cache writeback helper compiled only when `CACHE_PUSH` is defined. `mcf_cache_push()` emits raw instruction word `0xf468` to perform `cpushl` across all ways/lines using constants like `CACHE_LINE_SIZE`, `DCACHE_SIZE`, and `CACHE_WAYS`; it depends on ColdFire cache geometry macros and assembler support limitations. Integration is low-level maintenance code; main risk is architecture/toolchain fragility because the instruction is hard-coded and correctness hinges on platform cache constants.

## `sources/bpf-next/arch/m68k/coldfire/clk.c`
Generic ColdFire clock framework shim implementing Linux `struct clk` operations with simple reference counting and optional MMIO gate control. Important symbols are `clk_enable()`, `clk_disable()`, `clk_get_rate()`, the `clk_ops0/clk_ops1` gate implementations, and helper initializers `__clk_init_enabled()`/`__clk_init_disabled()`; it depends on platform-defined `struct clk` objects/macros from `mcfclk.h` and power-management register macros such as `MCFPM_PPMCR0`. Integration is shared by SoC files that declare clocks; risks are no underflow protection on `enabled`, dummy rate/parent APIs that deliberately WARN, and reliance on caller-supplied static clock descriptions.

## `sources/bpf-next/arch/m68k/coldfire/device.c`
Common platform-device enumerator for ColdFire SoCs: UARTs, FEC Ethernet, QSPI, I2C, eDMA, eSDHC, and FlexCAN. Core symbols are the many `platform_device`/`resource` tables plus QSPI chip-select GPIO callbacks (`mcf_cs_setup/select/deselect`) and `mcf_init_devices()`; it depends on SoC register macros from `mcfsim.h`, GPIO, DMA slave maps, and driver-specific platform-data headers. Integration role is central device registration shared across SoCs; risks are compile-time shape changes via `#ifdef`, hard-coded resource/IRQ maps, and manual pin/IRQ setup that can drift from actual silicon variants.

## `sources/bpf-next/arch/m68k/coldfire/dma_timer.c`
Clocksource and `sched_clock()` implementation backed by DMA timer 0. `init_cf_dt_clocksource()` programs free-run mode, `cf_dt_get_cycles()` reads `DTCN0`, and `cycles2ns()`/`sched_clock()` derive nanoseconds using `DMA_FREQ`; it depends on raw MMIO access and `MCF_CLK`/timer register definitions. Integration is a lightweight timekeeping source for certain ColdFire parts; risks are no interrupt-driven synchronization, 32-bit wraparound roughly every minutes, and comments noting frequency assumptions.

## `sources/bpf-next/arch/m68k/coldfire/entry.S`
ColdFire exception/syscall entry assembly implementing system call dispatch, IRQ entry, return-to-user/kernel paths, and context switching. Important symbols are `system_call`, `inthandler`, `ret_from_exception`, and `resume`, plus thread-info flag checks for tracing, rescheduling, and preemption; it depends on macros from `entry.h`, `thread_info.h`, and ABI offsets from `asm-offsets.h`. Integration is the core low-level ABI boundary; risks center on exact stack layout assumptions, conditional preemption paths, and architecture-specific register save/restore correctness.

## `sources/bpf-next/arch/m68k/coldfire/firebee.c`
Board file for FireBee that registers one 8 MB `physmap-flash` device with three fixed partitions (`dBUG`, `FPGA`, `image`). Main symbols are partition definitions, `firebee_flash_resource`, and `init_firebee()` via `arch_initcall`; dependencies are platform-device and MTD physmap infrastructure. Integration is simple board storage exposure; risk is entirely static partitioning/addressing with no runtime validation.

## `sources/bpf-next/arch/m68k/coldfire/gpio.c`
Generic ColdFire GPIO implementation, exporting raw helpers and optionally a `gpiolib` `gpio_chip`. Key symbols are `__mcfgpio_get_value/set_value`, direction helpers, `mcfgpio_to_irq()`, and `mcfgpio_chip`; it depends on SoC GPIO register mapping macros such as `__mcfgpio_podr()` and optional separate set/clear registers for higher GPIO ranges. Integration is both internal GPIO API and Linux GPIO provider; risks are stubbed `request()`, coarse IRQ-off critical sections, and per-silicon assumptions hidden behind macros.

## `sources/bpf-next/arch/m68k/coldfire/head.S`
Early ColdFire boot assembly: disables interrupts/cache, optionally sets MBAR/MMU, probes RAM size, relocates ROMFS, clears `.bss`, seeds machine-type globals, and jumps into `start_kernel`. Key items are the `GET_MEM_SIZE` macro variants, exported `_rambase/_ramend/_ramvec/_ramstart`, `PLATFORM_SETUP` hook, and MMU identity-map path; it depends on many config-time macros (`CONFIG_RAMSIZE`, `CONFIG_VECTORBASE`, `CACHE_MODE`, `ACR*`). Integration is the architecture reset vector path; risks are SoC-specific RAM-sizing heuristics, hard-coded memory assumptions, and very tight coupling to linker symbols and startup constants.

## `sources/bpf-next/arch/m68k/coldfire/intc-2.c`
Interrupt-controller driver for newer ColdFire INTC blocks with 56 programmable plus 7 edge-port sources, optionally doubled across two controllers. Core symbols are `intc_irq_mask/unmask/ack/set_type/startup`, two `irq_chip` variants for normal and edge-port IRQs, and `init_IRQ()`; dependencies are INTC MMIO registers, edge-port registers, and Linux generic IRQ handlers. Integration is primary IRQ domain setup for several SoCs; risks include one-time descending priority assignment via `intc_intpri--`, manual “maskall” bit handling, and split logic for edge-triggered external lines.

## `sources/bpf-next/arch/m68k/coldfire/intc-5249.c`
Second interrupt-controller support for M5249 GPIO interrupts. It installs `intc2_irq_gpio_chip` with simple enable/disable/ack MMIO on `MCFSIM2_GPIOINT*` and binds IRQs `MCF_IRQ_GPIO0..7` to `handle_edge_irq` in `mcf_intc2_init()`. Integration is additive GPIO IRQ wiring on top of the base controller; risk is narrow scope and fixed IRQ span with no trigger-type programming.

## `sources/bpf-next/arch/m68k/coldfire/intc-525x.c`
Variant of the second GPIO interrupt controller for 525x with independent rising/falling enable bits. Important symbols are `intc2_irq_gpio_mask/unmask/ack`, trigger-type validation in `intc2_irq_gpio_set_type()`, and `MCFINTC2_INTBASE` setup; it depends on `irqd_get_trigger_type()` and dual-bit GPIOINT registers. Integration is board/SoC GPIO edge IRQ support; risks are only edge-trigger types being accepted and behavior depending on callers setting trigger type before unmask.

## `sources/bpf-next/arch/m68k/coldfire/intc-5272.c`
Completely separate interrupt-controller implementation for the older 5272. The central structure is `intc_irqmap[]`, mapping logical IRQs to packed ICR fields and edge-ack semantics; `intc_irq_mask/unmask/ack/set_type()` manipulate those fields, and `intc_external_irq()` provides a custom flow for edge-triggered externals. Integration is standalone IRQ infrastructure for 5272; risks are dense register encoding, side effects where masking also acks, and full dependence on the hand-maintained map table.

## `sources/bpf-next/arch/m68k/coldfire/intc-simr.c`
Interrupt-controller driver for SIMR/CIMR-style ColdFire parts (5208/5207/532x and related variants). Important pieces are controller selection across up to three units, external-edge-port handling through `irq2ebit()`, `intc_irq_startup()` setting ICR priority 5, and `init_IRQ()` masking all sources then attaching chip/handler pairs. Integration is another SoC-family IRQ backend; risks are heavy compile-time branching, special 520x external IRQ numbering, and fixed per-vector priority policy.

## `sources/bpf-next/arch/m68k/coldfire/intc.c`
Support for the oldest ColdFire interrupt controller using one IMR and optional AVR autovector control. Key symbols are global `mcf_irq2imr[]`, `mcf_setimr()`/`mcf_clrimr()` width variants, `mcf_autovector()`, and `init_IRQ()` attaching a single level-trigger chip to all IRQs; it depends on per-platform population of `mcf_irq2imr` via `mcf_mapirq2imr()`. Integration is legacy IRQ masking for early parts; risks are sparse mapping semantics where IRQ 0 means “no IMR bit,” and no real trigger-type support.

## `sources/bpf-next/arch/m68k/coldfire/m5206.c`
Platform setup for M5206 boards. It defines simple `pll`/`sys` clocks, optional I2C IRQ setup, copies board command lines from flash for `CONFIG_NETtel`, maps selected external IRQs to IMR bits, assigns `mach_sched_init = hw_timer_init`, and registers clock lookups. Integration is SoC-specific BSP glue over generic timers/IRQ/core device code; risks are fixed flash command-line addresses and manual IRQ mapping.

## `sources/bpf-next/arch/m68k/coldfire/m520x.c`
Platform file for M520x with a full set of gateable clocks declared via `DEFINE_CLK`, plus pinmux init for QSPI, I2C, UARTs, and FEC. `m520x_clk_init()` explicitly enables/disables chosen clocks before `clkdev_add_table()`, and `config_BSP()` wires timer init and peripheral pin setup. Integration is representative of newer ColdFire SoCs that use the generic `clk.c` gating model; risks are static enable policy and direct register pinmux programming.

## `sources/bpf-next/arch/m68k/coldfire/m523x.c`
M523x BSP glue: simple `pll`/`sys` clocks plus QSPI/I2C/FEC pin assignment and timer hookup. Main symbols are `m523x_clk_lookup`, `m523x_qspi_init()`, `m523x_i2c_init()`, `m523x_fec_init()`, and `config_BSP()`. Integration is lightweight SoC setup; risks are entirely compile-time feature/pinmux branching.

## `sources/bpf-next/arch/m68k/coldfire/m5249.c`
M5249 platform support with clock lookup table, optional `smc91x` platform device for `CONFIG_M5249C3`, QSPI/I2C interrupt setup, and GPIO-based NIC interrupt enablement. `config_BSP()` selects timer init and peripheral IRQ config, while `init_BSP()` registers board devices. Integration combines legacy IMR-based IRQ mapping with second-controller priority programming; risks are board-specific magic register values and split interrupt models for the two I2C controllers.

## `sources/bpf-next/arch/m68k/coldfire/m525x.c`
M525x BSP setup: `pll`/`sys` clocks, QSPI GPIO-function pinmux plus IRQ setup, second-I2C priority programming, and standard timer hookup. The visible role is straightforward SoC initialization with `clkdev_add_table()` after peripheral register writes. Risks are direct GPIOFUNC manipulation and the same mixed interrupt-controller scheme seen on 5249.

## `sources/bpf-next/arch/m68k/coldfire/m5272.c`
M5272-specific BSP code. It exposes software GPIO shadow globals `ppdata`/`ledbank`, defines clocks, enables UART pins, supplies a watchdog-based `m5272_cpu_reset()`, optionally sets vector base and copies flash command lines for several boards, then registers clocks in `init_BSP()`. Integration is special because 5272 has its own interrupt controller and reset model; risks are board-specific flash offsets and perpetual reset spin.

## `sources/bpf-next/arch/m68k/coldfire/m527x.c`
Platform support for 5270/5271/5274/5275 families with clock lookups and pinmux setup for QSPI, I2C, UART, and one or two FECs. `config_BSP()` just sequences these initializers and sets `mach_sched_init`. Integration is another SoC pin/clock layer; risks are many `CONFIG_M5271` vs `CONFIG_M5275` register-width divergences.

## `sources/bpf-next/arch/m68k/coldfire/m528x.c`
M528x BSP file with clock lookup, pinmux for QSPI/I2C/UART/FEC, optional `mach_halt` handlers for WildFire boards, and timer hookup. Notable symbols are `wildfire_halt()` and `wildfiremod_halt()`, which drive MMIO GPIO to halt/hibernate hardware. Integration is standard platform init plus board-specific halt behavior; risks are hard-coded side-effectful GPIO writes and no abstraction around halt semantics.

## `sources/bpf-next/arch/m68k/coldfire/m5307.c`
M5307 platform support. It exposes `ppdata`/`ledbank`, defines `pll`/`sys` clocks, optionally copies flash command lines for several boards, maps selected external IRQs, optionally disables BDM clocking with `wdebug()`, initializes I2C IRQ routing, and registers clocks. Integration is legacy BSP glue similar to M5206/M5407; risks are fixed command-line addresses and debug-hardware side effects.

## `sources/bpf-next/arch/m68k/coldfire/m53xx.c`
Large M53xx BSP covering clock-gate topology, command-line import from flash, pinmux for UART/FEC/QSPI/I2C, optional BDM disable, and extensive early board init helpers (`sysinit()`, `clock_pll()`, `wtm_init()`, `scm_init()`, `fbcs_init()`, `sdramc_init()`, `gpio_init()`). Integration spans both Linux-visible clock registration and pre-kernel hardware programming for PLL, chip selects, and SDRAM. Main risks are extensive magic constants, SDRAM/PLL sequencing sensitivity, and custom early-init code that is tightly coupled to a specific memory map.

## `sources/bpf-next/arch/m68k/coldfire/m5407.c`
M5407 BSP: simple clocks, I2C IRQ setup, mapping of primary external IRQ levels, timer hook, and clock registration. It is structurally close to M5206/M5307 and serves as thin SoC glue. Risks are again static IRQ mapping and direct register programming with no runtime discovery.

## `sources/bpf-next/arch/m68k/coldfire/m5441x.c`
M5441x support with many clock declarations across three clock banks, explicit enable/disable policy, SDHC-specific `clk_ops2`, UART/FEC pin init, and timer hookup. The lookup table binds clocks for UARTs, I2C, DSPI, eDMA, FEC, switch, RNG, SDHC, etc.; integration is a richer gated-clock SoC using the common ColdFire device layer. Risks include broad static clock policy, duplicated naming inconsistencies (`flexcan` clocks registered under `"mcfcan.*"` labels), and direct pinmux writes without separate pinctrl state.

## `sources/bpf-next/arch/m68k/coldfire/m54xx.c`
54xx BSP with simple `pll`/`sys` clocks, PSC UART and I2C pin setup, and watchdog-style reset through GPT. `config_BSP()` sets `mach_reset`, `mach_sched_init`, initializes pins, and registers clocks; it depends on `m54xxsim.h` and GPT register definitions. Integration role is modest compared with 53xx/5441x; risk is direct low-level reset/timer register control.

## `sources/bpf-next/arch/m68k/coldfire/mcf8390.c`
Tiny board-support shim registering an `"mcf8390"` platform device with one MEM and one IRQ resource derived from `asm/mcf8390.h`. Integration is pure device enumeration via `arch_initcall`; the only meaningful study point is that address/IRQ come entirely from platform header macros.

## `sources/bpf-next/arch/m68k/coldfire/nettel.c`
NETtel board code for two SMC91x NICs. It remaps one NIC’s address decode, sets chip-select timing, enables autovectoring, writes MAC addresses from flash (or a default), and registers two `smc91x` platform devices; key helpers are `nettel_smc91x_init()` and `nettel_smc91x_setmac()`. Integration is highly board-specific bring-up layered on legacy ColdFire IRQ/GPIO APIs; risks are magic flash/MMIO constants and low-level remap sequencing.

## `sources/bpf-next/arch/m68k/coldfire/pci.c`
ColdFire host-PCI bridge implementation. Important symbols are config-space accessors `mcf_pci_readconfig()`/`writeconfig()`, slot-to-device/IRQ translation tables, resource windows for PCI MEM/IO/bus numbers, and `mcf_pci_init()` which resets the bus, programs bridge windows, maps IO/config space with `ioremap`, and scans the root bus. Integration is subsystem-level host bridge support; risks are fixed host slot whitelist logic, MMIO-heavy sequencing, and dependence on platform address constants from `m54xxpci.h`.

## `sources/bpf-next/arch/m68k/coldfire/pit.c`
Clockevent and clocksource implementation using ColdFire PIT timer 1. Key pieces are `cf_pit_clockevent`, `pit_tick()`, `pit_read_clk()`, and `hw_timer_init()` which programs periodic/oneshot modes, requests `MCF_IRQ_PIT1`, and registers both event and source. Integration is one of several alternative timekeeping backends selected by Kconfig/Makefile; risks are 16-bit event range limits and a global `pit_cnt` accumulator updated only in IRQ context.

## `sources/bpf-next/arch/m68k/coldfire/reset.c`
Common reset hook installer for most ColdFire SoCs. Depending on available register macros, `mcf_cpu_reset()` either arms the watchdog through `MCFSIM_SYPCR` and spins or writes `MCF_RCR_SWRESET`; `mcf_setup_reset()` assigns it to `mach_reset`. Integration is shared fallback reset logic; risk is compile-time dual definitions and hardware-specific behavior differences hidden behind `#ifdef`.

## `sources/bpf-next/arch/m68k/coldfire/sltimers.c`
Slice-timer backend for system tick, clocksource, and optional high-frequency profiling. `hw_timer_init()` configures timer 0 and registers `mcfslt_clk`; with `CONFIG_HIGHPROFILE`, timer 1 gets `mcfslt_profile_tick()` at `PROFILEHZ=1013`. Integration is the timing backend for 54xx-style slice timers; risks are count-down semantics requiring careful off-by-one handling and global software counters similar to other timer backends.

## `sources/bpf-next/arch/m68k/coldfire/stmark2.c`
Board file for STMARK2 with SPI flash and DSPI0 controller registration. It defines flash partitions, `spi_board_info` for an `m25p80`/`is25lp128` chip on CS1, DSPI platform data/resources including DMA channels, and `init_stmark2()` that programs pin muxes before registering devices. Integration is board-specific SPI storage exposure; risks are mandatory manual pinmux and fully static bus/CS/DMA assumptions.

## `sources/bpf-next/arch/m68k/coldfire/timers.c`
Generic ColdFire timer backend using the classic timer module, plus optional high-profile timer 2 support. Main symbols are `hw_timer_init()`, `mcftmr_tick()`, `mcftmr_read_clk()`, `mcftmr_clk`, `init_timer_irq()`, and `coldfire_profile_init()`; it depends on timer register layouts and legacy IRQ mapping helpers. Integration is the default timekeeping path for many older SoCs; risks are per-SoC TRR register width differences and exact interrupt setup through old ICR/IMR interfaces.

## `sources/bpf-next/arch/m68k/coldfire/vectors.c`
High-level trap vector installation for ColdFire. `trap_init()` fills `_ramvec` with `trap` or `inthandler`, special-cases bus error and syscall vectors, and optionally installs `dbginterrupt` when `TRAP_DBG_INTERRUPT` is enabled. Integration is the C-side companion to `head.S`/`entry.S`; risk is direct vector-table mutation based on fixed vector ranges.

## `sources/bpf-next/arch/m68k/emu/Makefile`
Small Kbuild file for ARAnyM/native-feature support. It always builds `natfeat.o` and conditionally adds block, console, and ethernet emulation drivers via `CONFIG_NFBLOCK`, `CONFIG_NFCON`, and `CONFIG_NFETH`. Study note: this directory is feature modularization rather than platform boot code.

## `sources/bpf-next/arch/m68k/emu/natfeat.c`
Core ARAnyM Native Features interface. It provides trap-based assembly entry points `nf_get_id_phys`/`nf_call`, safe wrapper `nf_get_id()` that copies names out of vmalloc memory, `nfprint()`, power-off support via `NF_SHUTDOWN`, and `nf_init()` which probes `NF_VERSION`/`NF_NAME` then registers `nf_poweroff`. Integration is the shared substrate used by `nfblock`, `nfcon`, and `nfeth`; risks are raw physical-address calling conventions and tight dependence on emulator-provided feature IDs.

## `sources/bpf-next/arch/m68k/emu/nfblock.c`
NatFeat block driver exposing ARAnyM XHDI disks as Linux block devices. Important symbols are `nfhd_read_write()`, `nfhd_get_capacity()`, `nfhd_submit_bio()`, `nfhd_init_one()`, and device list management around `major_num`; it depends on `nf_call`, block layer disk allocation, and physical-address access for BIO segments. Integration is emulated storage plumbing; risks are no per-request error checking, sector/block shifts tied to power-of-two sizes, and direct use of `bvec_phys()`.

## `sources/bpf-next/arch/m68k/emu/nfcon.c`
NatFeat-backed console and tty driver writing to `NF_STDERR`. Core parts are `nfputs()`, console ops `nfcon_write`/`nfcon_device`, tty ops, optional early console enable through `early_param("debug", ...)`, and init/exit registration. Integration provides both printk console and `/dev/nfcon`; risks are write-only design, fixed 64-byte chunking, and no receive path.

## `sources/bpf-next/arch/m68k/emu/nfeth.c`
ARAnyM NatFeat ethernet driver. It uses `nf_call` APIs like `XIF_START/STOP/READBLOCK/WRITEBLOCK`, registers up to `MAX_UNIT` netdevices, handles IRQ-driven RX in `nfeth_interrupt()`, and transmits via `nfeth_xmit()`. Integration is emulated network access; risks are limited error handling from NatFeat calls, shared IRQ assumptions, and no NAPI or queue management beyond basic start/stop.

## `sources/bpf-next/arch/m68k/fpsp040/Makefile`
Build list for the 68040 Floating Point Software Package. It assembles a large set of math, exception, and conversion routines such as `bindec.o`, `binstr.o`, `decbin.o`, and numerous `x_*` handlers. Study note: this directory is a tightly coupled assembly runtime, so object composition matters for symbol availability more than C-layer configuration.

## `sources/bpf-next/arch/m68k/fpsp040/bindec.S`
Packed-decimal conversion from extended-precision binary input to BCD string form. Key entry points are `bindec` and helper branch target `sc_mul`; the routine normalizes denormals, estimates decimal exponent (`ILOG`), chooses power-of-ten tables/rounding modes, scales and rounds, converts mantissa/exponent through `binstr`, and writes sign/exponent fields into `FP_SCR1`. Integration role is FPSP decimal formatting support; risks are high algorithmic complexity, many scratch-frame dependencies from `fpsp.h`, and correctness sensitivity around denormal handling and rounding-table selection.

## `sources/bpf-next/arch/m68k/fpsp040/binstr.S`
Helper that converts a 64-bit binary fraction in `d2:d3` into packed BCD digits at `a0`. It repeatedly multiplies by 10 using `*8 + *2`, extracts the generated decimal digit, and stores nibbles bytewise; it depends only on register protocol documented in comments and FPSP scratch layout expectations. Integration is a core subroutine used by decimal conversion paths like `bindec`; main risk is opaque bit-level assembly that assumes exact caller setup.

## `sources/bpf-next/arch/m68k/fpsp040/bugfix.S`
Processor-erratum workaround code for 68040 FPSP bug 1238. Entry `b1238_fix` inspects saved busy-frame metadata (`CMDREG*`, `CU_SAVEPC`, dirty bits, tags), detects opclass/register-conflict cases, sometimes replays/restores FPU state via `frestore`/`fsave`, rewrites command formats, and can jump to `fpsp_fmt_error` when recovery is impossible. Integration is post-exception repair logic inside FPSP; risks are extreme dependence on exact frame format/version and highly specialized control flow.

## `sources/bpf-next/arch/m68k/fpsp040/decbin.S`
Inverse of `bindec`: converts normalized packed BCD from `ETEMP(a6)` into exact extended-precision value in `fp0`. Main stages are exponent decode (`calc_e`), mantissa accumulation (`calc_m`), append/strip-zero normalization (`ap_st_z`/`ap_st_n`), power-of-ten synthesis with directed rounding (`pwrten`), and final multiply/divide (`norm`); it depends on `PTENRN/RM/RP` tables and FPSP frame macros. Integration is FPSP decimal input parsing; risks are again rounding-table complexity and strong coupling to packed-decimal representation details.
