## `sources/bpf-next/drivers/char/ds1620.c`
- Purpose: NetWinder-only misc char driver for a Dallas DS1620 temperature sensor/thermostat, exposing `/dev/temp` ioctls/read and optional `/proc/therm`.
- Important symbols: DS1620 command opcodes (`THERM_*`), `CFG_CPU`, `ds1620_out()`/`ds1620_in()` for bit-banged transactions, `cvt_9_to_int()` for signed 9-bit conversion, `ds1620_ioctl()` for thermostat/fan ABI, `ds1620_miscdev`.
- Dependencies: NetWinder GPIO/CPLD helpers (`nw_gpio_*`, `nw_cpld_modify`, `nw_gpio_lock`), machine gating via `machine_is_netwinder()`, thermostat ABI from `<asm/therm.h>`.
- Integration role: Bridges machine-specific GPIO lines to a generic userspace temperature/fan control interface; initializes sensor conversion and briefly manipulates thresholds to kick the fan at module load.
- Risks: Hardware access assumes exclusive GPIO sequencing under raw spinlock; direct Fahrenheit single-byte read ABI is narrow and legacy; fan behavior depends on `system_rev`; no bounds checking on user-provided thermostat values beyond privilege checks.
- Study notes: Read path returns Fahrenheit as `signed char`, while ioctls expose Celsius/half-degree raw values; mutex only serializes ioctls, not plain reads.

## `sources/bpf-next/drivers/char/dsp56k.c`
- Purpose: Atari DSP56001 character driver handling firmware bootstrap/upload and host-port word-oriented I/O.
- Important symbols: `dsp56k_upload()` loads `dsp56k/bootstrap.bin` then user binary, `handshake`/`tx_wait`/`rx_wait` macros drive polling transfers, `dsp56k_ioctl()` implements upload/word-size/host-flag/host-command ABI, `dsp56k_open()` enforces single-user access.
- Dependencies: Atari hardware globals (`dsp56k_host_interface`, `sound_ym`), firmware loader, platform device created only to satisfy `request_firmware()`, major `DSP56K_MAJOR`, ABI from `<asm/dsp56k.h>`.
- Integration role: Old-style `register_chrdev` driver plus class/device node; provides low-level DSP bootstrap and mailbox access for userspace tools.
- Risks: Extensive macro-based control flow obscures error paths; many `get_user`/`put_user` results inside transfer macros are ignored; no `llseek` semantics beyond noop; firmware bootstrap length must be multiple of 3 bytes.
- Study notes: `tx_wsize`/`rx_wsize` control framing as 8/16/24/32-bit host words; upload path hard-caps user payload at `3*64*1024`.

## `sources/bpf-next/drivers/char/dtlk.c`
- Purpose: Legacy driver for the DoubleTalk PC speech synthesizer, mapping TTS output, LPC index reads, and interrogation/status ioctls onto Unix stream I/O.
- Important symbols: `dtlk_read()` pulls index markers from LPC port, `dtlk_write()` streams bytes to TTS port with pacing, `dtlk_poll()` uses a timer because hardware has no interrupts, `dtlk_interrogate()` parses device settings into `struct dtlk_settings`.
- Dependencies: Raw ISA I/O (`inb_p/outb_p`), port probing over `dtlk_portlist`, char-device registration, ABI/header from `<linux/dtlk.h>`.
- Integration role: Auto-detects the board at known I/O bases, exposes one minor device, and provides speech/status access for accessibility tooling.
- Risks: `dtlk_busy` is never set, so intended exclusive-open protection is ineffective; many timing loops depend on `loops_per_jiffy`; driver is polling-only and can block for long timeouts; parsing assumes device response format exactly.
- Study notes: `read()` is only valid if indexing support is detected during probe; cleanup says “goodbye” before clearing the device.

## `sources/bpf-next/drivers/char/hangcheck-timer.c`
- Purpose: Watchdog-like timer that detects scheduler/timer delays larger than a configured margin and optionally dumps tasks or reboots.
- Important symbols: module params `hangcheck_tick`, `hangcheck_margin`, `hangcheck_reboot`, `hangcheck_dump_tasks`; `hangcheck_fire()` compares `ktime_get_ns()` deltas against `hangcheck_tsc_margin`.
- Dependencies: timer API, reboot API, optional SysRq task dump path, kernel command-line parsing via `__setup` when built-in.
- Integration role: Periodically re-arms a timer and uses high-resolution monotonic time as the “should have fired” reference.
- Risks: Uses wall-clock delay heuristic, not actual I/O fencing; overflow fallback in delta computation is approximate (“or something” comment); false positives possible under extreme suspend/latency conditions.
- Study notes: Defaults are 180s tick and 60s margin in this file, not the older comment example.

## `sources/bpf-next/drivers/char/hpet.c`
- Purpose: Full HPET userspace driver exposing `/dev/hpet`, polling/read/ioctl, async notification, optional MMAP, ACPI discovery, and per-timer interrupt setup.
- Important symbols: `struct hpet_dev` and `struct hpets` model timer instances and blocks; `hpet_interrupt()` maintains periodic/non-periodic behavior; `hpet_ioctl_common()` implements `HPET_*` ABI; `hpet_alloc()` registers discovered HPET blocks; `hpet_acpi_probe()` walks `_CRS`.
- Dependencies: ACPI resources and GSI registration, MMIO HPET register definitions from `<linux/hpet.h>`, miscdevice/sysctl infrastructure, compat ioctl path, optional `CONFIG_HPET_MMAP`.
- Integration role: User-facing bridge from ACPI-described HPET hardware to a character device with timer allocation, interrupt routing, calibration, and frequency control.
- Risks: Large shared-state surface under spinlock/mutex; interrupt routing logic depends on platform IRQ model; calibration and comparator programming are timing-sensitive; resource lifetime is complex and module metadata is commented out.
- Study notes: `hpet_open()` allocates the first unopened timer across all HPET blocks, not a specific minor; frequency requests above `hpet_max_freq` require `CAP_SYS_RESOURCE`.

## `sources/bpf-next/drivers/char/hw_random/Kconfig`
- Purpose: Kconfig menu defining the hwrng core and a large matrix of architecture/platform-specific RNG drivers.
- Important symbols/configuration: `HW_RANDOM` core tristate defaults to `m`; each `HW_RANDOM_*` option binds a driver module name, dependencies (`HAS_IOMEM`, `PCI`, `OF`, arch guards, firmware interfaces), and defaults.
- Dependencies: Kconfig symbols across many subsystems; `UML_RANDOM` selects `HW_RANDOM`.
- Integration role: Build-time feature gate and platform routing for `rng-core` plus individual providers.
- Risks: Defaults vary by platform and can silently enable many drivers under `COMPILE_TEST`; some entries depend redundantly on `HW_RANDOM` even inside the menu.
- Study notes: Useful map from config symbol to module filename, especially for matching with the Makefile.

## `sources/bpf-next/drivers/char/hw_random/Makefile`
- Purpose: Build manifest wiring `CONFIG_HW_RANDOM*` symbols to object files.
- Important symbols/configuration: `rng-core-y := core.o`; most drivers are single-object; exceptions include `n2-rng-y := n2-drv.o n2-asm.o` and `CONFIG_HW_RANDOM_CAVIUM` building both PF and VF objects.
- Dependencies: Kbuild object composition and the Kconfig symbols from the sibling `Kconfig`.
- Integration role: Converts configuration choices into actual linked modules/built-ins.
- Risks: Multi-object mappings imply cross-file ABI coupling (`n2-*`, Cavium PF/VF); module names differ from file basenames in some cases (`mpfs-rng.o`, `jh7110-trng.o`).
- Study notes: This is the quickest inventory of which source files participate in the RNG subsystem and which ones are composite.

## `sources/bpf-next/drivers/char/hw_random/airoha-trng.c`
- Purpose: Platform hwrng driver for Airoha EN7581 TRNG with interrupt-driven startup health check and polled data reads.
- Important symbols: register map around `TRNG_IP_RDY`, `TRNG_HEALTH_TEST_STATUS`, `TRNG_RAW_DATA_OUT`; `airoha_trng_init()` enables RNG, exits reset, waits for completion IRQ and readiness bits; `rng.quality = 900`.
- Dependencies: platform IRQ, completion API, `readl_poll_timeout`, DT match `"airoha,en7581-trng"`, hwrng core.
- Integration role: Uses IRQ only for startup health-check completion, then serves 32-bit raw words to the hwrng core.
- Risks: Completion object is only initialized once and not reinitialized in `init()`, so repeated init cycles may observe stale completion state; read path ignores `max` granularity and always returns 4 bytes; health failures only check reset-startup flags.
- Study notes: `RAW_DATA_EN` explicitly selects raw output, not post-processed entropy.

## `sources/bpf-next/drivers/char/hw_random/amd-rng.c`
- Purpose: Legacy PCI-discovered AMD 76x/768-style RNG driver using PM I/O space.
- Important symbols: `amd_rng_read()` polls `RNGDONE` then reads `RNGDATA`; `amd_rng_init()` enables RNG and PMIO via PCI config bytes `0x40/0x41`; manual module-global `struct hwrng amd_rng`.
- Dependencies: PCI config space discovery by ID table, `request_region` + `ioport_map`, hwrng core.
- Integration role: Scans PCI devices at module init without registering a PCI driver, then registers exactly one hwrng provider if found.
- Risks: Global singleton object prevents multiple devices; read loop timeout is derived from requested bytes and may return partial data; manual lifetime management is older and less robust than devm patterns.
- Study notes: This driver uses `.read`, not `.data_present/.data_read`, so core buffering paths call it directly.

## `sources/bpf-next/drivers/char/hw_random/arm_smccc_trng.c`
- Purpose: Firmware-backed hwrng driver using the Arm SMCCC TRNG interface rather than direct hardware registers.
- Important symbols: `ARM_SMCCC_TRNG_RND{32,64}` selection by word size, `MAX_BITS_PER_CALL`, `copy_from_registers()` packing `a3/a2/a1`, `smccc_trng_read()` with retry-on-`NO_ENTROPY`.
- Dependencies: platform device named `smccc_trng`, Arm SMCCC 1.1 invoke API, hwrng core.
- Integration role: Presents higher-exception-level entropy sources as a normal hwrng provider, abstracting firmware transport details.
- Risks: Copy order is firmware-ABI-sensitive; repeated no-entropy responses cap out after `SMCCC_TRNG_MAX_TRIES`; no probe-time capability check is visible here.
- Study notes: Per-call payload is at most three machine words, because entropy comes back in argument registers.

## `sources/bpf-next/drivers/char/hw_random/atmel-rng.c`
- Purpose: Atmel/Microchip TRNG driver with optional half-rate mode and runtime PM.
- Important symbols: `atmel_trng_wait_ready()`, `atmel_trng_init()` enabling clock and writing `TRNG_KEY | 1` to `TRNG_CR`, DT match data controlling `has_half_rate`, runtime PM autosuspend.
- Dependencies: platform MMIO, clock framework, runtime PM, DT compatibles for `at91sam9g45` and `sam9x60`.
- Integration role: Simple 32-bit word source registered via `devm_hwrng_register`, with power-saving around reads.
- Risks: Read path assumes caller requests at least 4 bytes; non-PM build uses manual init/cleanup in probe/remove while PM build shifts that into runtime callbacks; half-rate selection depends on input clock >100 MHz.
- Study notes: Reading `TRNG_ISR` after `TRNG_ODATA` is intentional to avoid re-reading the same word if ready reasserted between status check and data fetch.

## `sources/bpf-next/drivers/char/hw_random/ba431-rng.c`
- Purpose: Silex Insight BA431 TRNG driver with error-state detection and deferred reset recovery.
- Important symbols: BA431 state machine (`enum ba431_state`), `ba431_trng_reset()`, async `reset_work`, `atomic_t reset_pending`, FIFO-based `ba431_trng_read()`.
- Dependencies: platform MMIO, `readx_poll_timeout` using a helper predicate, workqueue API, DT compatible `"silex-insight,ba431-rng"`.
- Integration role: Feeds FIFO words to hwrng consumers and schedules background reset when the hardware enters an error state.
- Risks: `n *= sizeof(data)` is likely a bug because `sizeof(data)` is pointer size, not `sizeof(*data)`; read path may misreport byte counts on 32/64-bit differences; reset is best-effort and asynchronous.
- Study notes: Error handling deliberately tolerates transient empty FIFO, but any invalid state triggers a reset worker rather than synchronous recovery.

## `sources/bpf-next/drivers/char/hw_random/bcm2835-rng.c`
- Purpose: Broadcom BCM2835/BCM63xx-style RNG driver with optional interrupt masking and clock/reset control.
- Important symbols: `rng_readl`/`rng_writel` endian-aware accessors, `RNG_WARMUP_COUNT`, `bcm2835_rng_init()` enabling clock, optional reset, interrupt mask, then warmup+enable.
- Dependencies: platform MMIO, optional clock/reset controllers, DT match data for NSP/BCM5301x interrupt masking.
- Integration role: Straightforward platform hwrng provider returning available FIFO words.
- Risks: Read path returns immediately with 0 if no words and `wait==false`; assumes data register can be drained word-by-word after single status sample; no explicit PM.
- Study notes: Big-endian MIPS gets raw accessors because those platforms flip peripheral byte order to CPU-native.

## `sources/bpf-next/drivers/char/hw_random/bcm74110-rng.c`
- Purpose: Broadcom BCM74110 FIFO-based RNG driver.
- Important symbols: `HOST_FIFO_COUNT`, `HOST_FIFO_DATA`, `bcm74110_rng_read()` with bounded microsecond wait/retry, singleton `bcm74110_hwrng` whose `priv` is set in probe.
- Dependencies: platform MMIO, DT compatible `"brcm,bcm74110-rng"`, hwrng core.
- Integration role: Reads FIFO occupancy and drains up to caller buffer size in words.
- Risks: Uses a global `struct hwrng`, so multiple device instances would alias state; timeout path returns 0 rather than error when FIFO stays empty; no init/cleanup hooks.
- Study notes: “Underrun” here means no FIFO data became available soon enough, not a hardware fault.

## `sources/bpf-next/drivers/char/hw_random/cavium-rng-vf.c`
- Purpose: Cavium/Marvell RNG virtual-function driver that exposes PF-provided entropy to guests/virtual functions and optionally checks PF health status.
- Important symbols: `check_rng_health()`, `rng_get_coprocessor_clkrate()`, `cavium_map_pf_regs()`, `cavium_rng_read()` reading 64-bit chunks from mapped result CSR.
- Dependencies: PCI VF device, optional PF CSR mapping via separate PF PCI function, Arm arch timer, CPU model detection for OcteonTx quirks.
- Integration role: Registers a VF-facing hwrng device while piggybacking on PF health telemetry when available.
- Risks: Health logic depends on timing heuristics and assumptions about CNTVCT tick rate; direct PF mapping from VF driver couples two PCI functions; no wait semantics, just immediate reads.
- Study notes: Health errors older than 10 ms are ignored as likely false positives.

## `sources/bpf-next/drivers/char/hw_random/cavium-rng.c`
- Purpose: PF-side driver that enables ThunderX RNG hardware and exposes one SR-IOV VF for consumption by the VF driver.
- Important symbols: `THUNDERX_RNM_ENT_EN`, `THUNDERX_RNM_RNG_EN`, `pci_enable_sriov(pdev, 1)`.
- Dependencies: PCI PF device `0xa018`, SR-IOV support, MMIO BAR0.
- Integration role: Control-plane counterpart to `cavium-rng-vf.c`; it does not register an hwrng itself.
- Risks: If VF creation fails, entropy source is disabled again; only one VF is enabled; no richer error recovery or health logic here.
- Study notes: This file mainly exists to provision the VF interface, not to service reads.

## `sources/bpf-next/drivers/char/hw_random/cctrng.c`
- Purpose: Arm CryptoCell TRNG driver with interrupt-driven entropy harvesting into a circular buffer plus runtime PM and FIPS error handling.
- Important symbols: `struct cctrng_drvdata`, circular buffer `data_buf/circ`, `pending_hw` atomic, `cctrng_read()` consumer path, `cc_trng_hw_trigger()`, `cc_trng_compwork_handler()` deferred ISR completion, ROSC sampling ratios from DT `arm,rosc-ratio`.
- Dependencies: CryptoCell register definitions from `cctrng.h`, IRQ/workqueue/PM/clk, FIPS hooks, DT compatibles for CryptoCell 703/713.
- Integration role: Acts as an asynchronous producer/consumer bridge between TRNG EHR interrupts and the synchronous hwrng core API.
- Risks: Concurrency is subtle across IRQ, workqueues, PM, and read-side lock; buffer refill is ignored when `spin_trylock` fails; driver intentionally panics on FIPS CRNGT error; “wait” argument is ignored in read.
- Study notes: Entropy is generated in EHR-sized chunks; driver rotates through multiple ring oscillators when autocorrelation/watchdog faults occur.

## `sources/bpf-next/drivers/char/hw_random/cctrng.h`
- Purpose: Local register/bitfield definition header for the CryptoCell TRNG driver.
- Important symbols/configuration: entropy quality constant `CC_TRNG_QUALITY`, ROSC count, EHR size, host/RNG IRQ masks, register offsets for RNG, host RGF, and NVM blocks.
- Dependencies: Used only by `cctrng.c`; relies on `BITS_PER_TYPE(u32)` from kernel bitops headers.
- Integration role: Encodes the hardware ABI that `cctrng.c` programs and interprets.
- Risks: Bit-shift/size constants must stay aligned with the hardware manual; several masks are built indirectly via macros in the `.c` file, so off-by-one errors here would propagate widely.
- Study notes: `CC_HOST_RNG_IRQ_MASK` is derived from the host IRR shift constant, not a hardcoded literal.

## `sources/bpf-next/drivers/char/hw_random/cn10k-rng.c`
- Purpose: Marvell CN10K PF RNG driver with hardware health reset through SMCCC and support for older/non-extended TRNG register layouts.
- Important symbols: `cn10k_is_extended_trng_regs_supported()`, `reset_rng_health_state()` SMC, `check_rng_health()`, `cn10k_read_trng()` handling both extended and fallback registers.
- Dependencies: PCI PF device `0xA098`, Arm SMCCC, MMIO BAR0, hwrng core.
- Integration role: Direct PF hwrng provider for CN10K/CNF10K families, including silicon revision quirks.
- Risks: Health reset errors surface as hard I/O failures; fallback zero-handling reconstructs 64-bit values via repeated reads and assumes zero may indicate entropy starvation rather than valid output; no remove hook.
- Study notes: Probe resets health state proactively before registration.

## `sources/bpf-next/drivers/char/hw_random/core.c`
- Purpose: Central hwrng framework implementing registration, current-source selection, `/dev/hwrng`, sysfs controls, background entropy feeding, and device-managed wrappers.
- Important symbols: global `current_rng`, `rng_list`, `hwrng_fill` thread, `hwrng_register()`/`hwrng_unregister()`, `set_current_rng()`, `rng_dev_read()`, sysfs attrs `rng_current`, `rng_available`, `rng_selected`, `rng_quality`.
- Dependencies: miscdevice, kthread, RCU, kref, completions, random subsystem (`add_hwgenerator_randomness`).
- Integration role: Arbitrates among multiple provider drivers and exposes both user consumption and entropy injection into the kernel pool.
- Risks: Lifetime is intricate: RCU pointer swaps, kref-driven deferred cleanup, separate read mutex, and background thread; `current_quality` is marked obsolete but still synchronized; read buffering is LIFO-style from the end of `rng_buffer`.
- Study notes: Providers can implement either `.read` or the older `.data_present/.data_read` split; best-quality RNG is auto-selected unless userspace pins one.

## `sources/bpf-next/drivers/char/hw_random/exynos-trng.c`
- Purpose: Exynos TRNG driver supporting both direct-register and secure-firmware (SMC) access modes.
- Important symbols: flag `EXYNOS_SMC`, `exynos_trng_do_read_reg()` FIFO read path, `exynos_trng_do_read_smc()` retrying `HWRNG_RET_RETRY_ERROR`, `exynos_trng_init_reg()` clock-divider programming, SMC opcodes `HWRNG_INIT/EXIT/GET_DATA/RESUME`.
- Dependencies: clocks, runtime PM, optional direct MMIO, Arm SMCCC, DT match data distinguishing legacy vs secure mode.
- Integration role: Abstracts platform differences where entropy is either accessible from Linux or only via secure monitor.
- Risks: SMC path copies 8 bytes per success and can return partial output silently on repeated retry errors; suspend/resume must sequence firmware exit/reinit correctly; direct-register path disables post-processing to expose raw data.
- Study notes: `exynos850` is marked SMC-backed via `.data = (void *)EXYNOS_SMC`.

## `sources/bpf-next/drivers/char/hw_random/geode-rng.c`
- Purpose: AMD Geode LX RNG driver discovered via PCI but operating through memory-mapped AES/RNG registers.
- Important symbols: `geode_rng_data_present()`, `geode_rng_data_read()`, global `geode_rng`, PCI scan at module init.
- Dependencies: PCI ID `PCI_DEVICE_ID_AMD_LX_AES`, BAR0 ioremap, hwrng core.
- Integration role: Old-style singleton provider using `.data_present/.data_read`.
- Risks: No PCI driver binding, so discovery happens only once at module init; hardcoded `ioremap` length `0x58`; no devm/resource-managed cleanup.
- Study notes: Presence polling is short and fixed at 20 x 10 µs.

## `sources/bpf-next/drivers/char/hw_random/hisi-rng.c`
- Purpose: HiSilicon Hip04/Hip05 RNG driver with configurable seed source.
- Important symbols: module param `seed_sel`, `hisi_rng_init()` seeds hardware using `get_random_bytes()` then enables LFSR or ring-oscillator reseeding, `hisi_rng_read()` returns one 32-bit word.
- Dependencies: platform MMIO, DT compatibles, hwrng core, kernel RNG for initial seed.
- Integration role: Simple platform hwrng provider for SoC RNG block.
- Risks: Read path ignores `max` and `wait`; module param uses old `S_IRUGO`; entropy quality is not declared, so core defaulting applies.
- Study notes: Hardware can auto-reload from either LFSR or ring oscillator depending on `seed_sel`.

## `sources/bpf-next/drivers/char/hw_random/histb-rng.c`
- Purpose: Hisilicon STB RNG driver with configurable post-processing depth exposed through sysfs.
- Important symbols: `histb_rng_init()` sets source, post-processing, and drop mode; `histb_rng_wait()` polls `DATA_COUNT`; `DEVICE_ATTR_RW(depth)` exposes `POST_PROCESS_DEPTH`.
- Dependencies: platform MMIO, DT compatible `"hisilicon,histb-rng"`, hwrng core, device attribute groups.
- Integration role: Platform hwrng provider plus a tunable quality/latency knob via sysfs.
- Risks: `histb_rng_read()` does pointer arithmetic on `void *data`, relying on compiler extension; wait path logs via global `pr_err` not device-specific; depth changes are unsynchronized with reads.
- Study notes: Comments document latency impact of `depth`, making this one of the few drivers with a user-visible quality/performance control.

## `sources/bpf-next/drivers/char/hw_random/imx-rngc.c`
- Purpose: Freescale i.MX RNGB/RNGC driver with interrupt-driven self-test/seed generation and runtime PM.
- Important symbols: `imx_rngc_self_test()`, `imx_rngc_init()` seeding loop with retry on statistical error, IRQ helpers `imx_rngc_irq_mask_clear()`/`imx_rngc_irq_unmask()`, `rng.quality = 19`.
- Dependencies: platform MMIO, clock, IRQ, runtime PM, DT compatible `fsl,imx25-rngb`.
- Integration role: Higher-assurance RNG provider that performs startup self-test and auto-seeding before serving FIFO output.
- Risks: Read path treats any empty FIFO/error as end-of-read and returns `-EIO` if nothing copied; init depends on interrupt/completion timing; self-test is module-param controlled and defaults on.
- Study notes: Automatic reseeding is enabled after successful init via `RNGC_CTRL_AUTO_SEED`.

## `sources/bpf-next/drivers/char/hw_random/ingenic-rng.c`
- Purpose: Ingenic pseudo-random/RNG driver covering JZ4780 and X1000 variants.
- Important symbols: version enum, `ingenic_rng_read()` with either `ERNG_READY` polling or fixed `udelay(20)` to avoid bit-shifted repeats, `ingenic_rng_init()` sets `ERNG_ENABLE`.
- Dependencies: platform MMIO, DT match data for SoC version, hwrng core.
- Integration role: Registers a platform RNG source; uses non-devm `hwrng_register`.
- Risks: No devm-managed hwrng registration; read path always returns one word; JZ4780 workaround is timing-based rather than status-based.
- Study notes: Comments explicitly warn continuous reads on older hardware can return shifted previous data.

## `sources/bpf-next/drivers/char/hw_random/ingenic-trng.c`
- Purpose: Ingenic X1830 true RNG driver.
- Important symbols: `CFG_GEN_EN`, `STATUS_RANDOM_RDY`, `ingenic_trng_read()` polling readiness, `ingenic_trng_init()`/`cleanup()` toggling generator enable.
- Dependencies: platform MMIO, enabled clock, DT compatible `"ingenic,x1830-dtrng"`, hwrng core.
- Integration role: Cleaner true-RNG counterpart to `ingenic-rng.c`, using devm registration and explicit ready status.
- Risks: Read path ignores `max` beyond one word and logs timeout through `pr_err`; no PM or batching.
- Study notes: This file is a minimal platform wrapper: enable, poll, read 32 bits.

## `sources/bpf-next/drivers/char/hw_random/intel-rng.c`
- Purpose: Legacy Intel chipset RNG driver with optional firmware hub detection and direct access to fixed MMIO/flash windows.
- Important symbols: RNG register layout at fixed `INTEL_RNG_ADDR`, FWH detection machinery (`intel_rng_hw_init`, `stop_machine`, BIOS/FWH config bytes), `intel_rng_init()` enabling hardware.
- Dependencies: PCI host bridge IDs, fixed physical mappings for RNG and FWH, `stop_machine` to safely issue flash read-ID cycles, hwrng core.
- Integration role: Old pre-PCI-driver style chipset probe that verifies presence of Intel 82802/FWH environment before exposing the RNG.
- Risks: Extremely platform-specific and timing-sensitive; fixed physical addresses and firmware-space poking are fragile; `no_fwh_detect` can bypass safety checks; singleton global state only.
- Study notes: This is one of the most invasive legacy drivers in the set because it temporarily repurposes firmware hub address space.

## `sources/bpf-next/drivers/char/hw_random/iproc-rng200.c`
- Purpose: Broadcom iProc/STB RNG200 driver with restart-on-fault logic.
- Important symbols: `iproc_rng200_restart()` resets RNG/RBG blocks and clears interrupts, `iproc_rng200_read()` checks failure bits and drains FIFO, init/cleanup just toggle `RNG_RBGEN`.
- Dependencies: platform MMIO, DT compatibles for several Broadcom SoCs, hwrng core.
- Integration role: Provides a robust read path that attempts one in-band hardware reset when NIST/master-fail bits appear.
- Risks: Only one reset attempt per read call; wait path can spin up to one second with microsecond sleeps; no PM/runtime gating.
- Study notes: Partial-word tail handling copies from a 32-bit temp, so callers can request arbitrary byte counts.

## `sources/bpf-next/drivers/char/hw_random/ixp4xx-rng.c`
- Purpose: Minimal Intel IXP46x pseudo-RNG driver.
- Important symbols: `ixp4xx_rng_data_read()` reads one word from the mapped register; probe rejects non-IXP46x CPUs.
- Dependencies: platform MMIO, CPU detection helper `cpu_is_ixp46x()`, DT compatible `"intel,ixp46x-rng"`, hwrng core.
- Integration role: Tiny platform adapter using only the legacy `.data_read` interface.
- Risks: No readiness polling, init, or cleanup hooks; singleton static hwrng object reused across devices.
- Study notes: The file advertises pseudo-random, matching the Kconfig wording.

## `sources/bpf-next/drivers/char/hw_random/jh7110-trng.c`
- Purpose: StarFive JH7110 TRNG driver using interrupts/completions for random generation and reseed operations, plus runtime PM and clocks/resets.
- Important symbols: control/status/interrupt register set, module params `autoreq` and `autoage`, `starfive_trng_cmd()` serializing writes to `CTRL`, `starfive_trng_irq()` completing random/reseed events and auto-reseeding on lockup.
- Dependencies: platform MMIO, IRQ, clocks, reset controller, runtime PM, DT compatible `"starfive,jh7110-trng"`.
- Integration role: Configures automatic reseed counters, triggers generate/reseed commands, and copies 128- or 256-bit result windows to hwrng callers.
- Risks: `pm_runtime_get_sync()` error handling is absent in read path; completion waits use microsecond-derived jiffies and can time out under scheduling noise; fields `mission`/`reseed` are set but unused in visible code.
- Study notes: The driver currently defaults to `PRNG_256BIT` mode and bounds each read to one hardware result block.

## `sources/bpf-next/drivers/char/hw_random/ks-sa-rng.c`
- Purpose: TI Keystone Security Accelerator TRNG driver using syscon control, explicit startup/refill timing, and the older hwrng `data_present/data_read` API.
- Important symbols: startup/refill cycle constants, `ks_sa_rng_init()` programming SA syscon and TRNG registers, `ready_ts`/`refill_delay_ns` timing model, `ks_sa_rng_data_present()` delaying until expected ready time.
- Dependencies: platform MMIO, syscon/regmap phandle `ti,syscon-sa-cfg`, clock, runtime PM, DT compatible `"ti,keystone-rng"`.
- Integration role: Bridges the SA subsystem’s RNG block into the generic hwrng core while respecting hardware refill cadence.
- Risks: Timing model assumes clock-derived delays are accurate; `data_present` sleeps based on predicted readiness rather than pure status polling; remove only handles PM, with hwrng unregistration delegated to devm.
- Study notes: Random output is 64 bits split across `output_l/output_h`.

## `sources/bpf-next/drivers/char/hw_random/meson-rng.c`
- Purpose: Amlogic Meson RNG driver with two hardware variants: simple direct-read and S4 seed-ready/run-state sequencing.
- Important symbols: per-compatible `struct meson_rng_priv` choosing `meson_rng_read` vs `meson_s4_rng_read`, `meson_rng_wait_status()`, optional `"core"` clock.
- Dependencies: platform MMIO, DT match data, hwrng core.
- Integration role: Abstracts variant-specific read semantics behind a shared probe and hwrng registration.
- Risks: Standard path always returns one word regardless of `max`; S4 path uses atomic polling and returns `-EBUSY` on timeout; no explicit init/cleanup hooks.
- Study notes: The S4 variant treats `RNG_S4_CFG` and `RNG_DATA` offsets differently from earlier Meson hardware.

## `sources/bpf-next/drivers/char/hw_random/mpfs-rng.c`
- Purpose: PolarFire SoC RNG driver implemented through the Microchip system controller mailbox, not direct MMIO RNG registers.
- Important symbols: mailbox command constants (`CMD_OPCODE 0x21`), `mpfs_rng_read()` looping `mpfs_blocking_transaction()` and copying up to 32-byte responses.
- Dependencies: `mpfs_sys_controller_get()`, MPFS mailbox/message/response structures from `soc/microchip/mpfs.h`, platform driver infrastructure, hwrng core.
- Integration role: Treats the system controller as the entropy provider and surfaces it as a normal hwrng device.
- Risks: Read path does repeated blocking mailbox transactions; `wait==false` only limits loop count after one transaction, not transaction blocking behavior itself.
- Study notes: Hardware response granularity is 32 bytes, larger than many other drivers’ 4-byte words.

## `sources/bpf-next/drivers/char/hw_random/mtk-rng.c`
- Purpose: Mediatek RNG driver with clock control and runtime PM autosuspend.
- Important symbols: `mtk_rng_init()` enables clock and `RNG_EN`, `mtk_rng_wait_ready()` polls `RNG_READY`, `rng.quality = 900`, PM ops call init/cleanup when `CONFIG_PM`.
- Dependencies: platform MMIO, named `"rng"` clock, runtime PM, DT compatibles for MT7986/MT7623.
- Integration role: Platform hwrng provider optimized for power gating between reads.
- Risks: `pm_runtime_get_sync()` return value in read is ignored; read only handles whole `u32`s; non-PM and PM builds differ materially in where init/cleanup are wired.
- Study notes: If `wait` is false and no word is ready, driver returns `0`; if `wait` is true and nothing is ever ready, it returns `-EIO`.

## `sources/bpf-next/drivers/char/hw_random/mxc-rnga.c`
- Purpose: Freescale i.MX RNGA driver using FIFO level polling and explicit GO/SLEEP control.
- Important symbols: `mxc_rnga_data_present()`, `mxc_rnga_data_read()` clearing error interrupts after reads, `mxc_rnga_init()` waking block and checking oscillator health, `mxc_rnga_cleanup()` stopping generation.
- Dependencies: platform MMIO, enabled clock, DT compatibles for i.MX21/i.MX31, hwrng core.
- Integration role: Older-style RNG provider using the split data-present/data-read core API.
- Risks: Probe forgets to call `platform_set_drvdata()`, so `mxc_rnga_remove()` will not recover the state it expects; read path returns 0 on post-read error and drops the sampled word.
- Study notes: This is a clear legacy counterpart to the newer interrupt-driven `imx-rngc.c`.

## `sources/bpf-next/drivers/char/hw_random/n2-asm.S`
- Purpose: SPARC Niagara2 assembler stubs wrapping Sun4v hypervisor RNG fast traps.
- Important symbols: entry points `sun4v_rng_get_diag_ctl`, `sun4v_rng_ctl_read_v1/v2`, `sun4v_rng_ctl_write_v1/v2`, `sun4v_rng_data_read_diag_v1/v2`, `sun4v_rng_data_read`; fast trap IDs from `asm/hypervisor.h`.
- Dependencies: SPARC sun4v hypervisor ABI and the companion C-side `n2rng.h`/driver logic.
- Integration role: Provides ABI-accurate low-level trap wrappers that store returned register values into caller-provided memory without exposing trap details to C.
- Risks: Extremely ABI-sensitive to register conventions and hypervisor call versions; v1/v2 entry points differ in argument packing and stored outputs.
- Study notes: All routines are thin wrappers around `ta HV_FAST_TRAP`, so correctness mostly lives in calling convention adherence.
