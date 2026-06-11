## `sources/bpf-next/drivers/mfd/da9052-core.c`
- Purpose: DA9052/DA9053 PMIC MFD core; defines regmap access policy, exported ADC helpers, fault-log handling, and child-device registration.
- Important symbols/config: `da9052_regmap_config` uses 8-bit reg/value widths with `REGCACHE_MAPLE`; `da9052_reg_readable/writeable/volatile()` hardcode the register ABI; `da9052_subdev_info` and optional `da9052_tsi_subdev_info` describe spawned functions.
- Dependencies/integration: relies on `da9052_reg_read/write()`, `da9052_irq_init/exit()`, platform data init hook, and property `dlg,tsi-as-adc`; `da9052_adc_manual_read()` waits on `done`, which is completed by the ADC IRQ path in `da9052-irq.c`.
- Risks: the temperature lookup table contains a conspicuous outlier `570366`, which looks typo-prone; `da9052_adc_read_temp()` treats `tbat <= 0` as failure, so raw zero cannot map through the table; register allowlists are large and manual, so drift vs silicon docs is easy.
- Study notes: init flow is `clear_fault_log -> pdata init -> irq init -> mfd_add_devices -> optional TSI child`; manual ADC builds a 10-bit result from `ADC_RES_H/L`.

## `sources/bpf-next/drivers/mfd/da9052-i2c.c`
- Purpose: I2C transport driver for DA9052-family PMICs.
- Important symbols/config: `da9052_i2c_fix()` implements a silicon erratum workaround by parking reads on `DA9052_PARK_REGISTER`; `da9052_i2c_disable_multiwrite()` forces single-write mode per errata item 24.
- Dependencies/integration: allocates `struct da9052`, attaches `fix_io`, initializes regmap via exported `da9052_regmap_config`, resolves chip type from I2C ID or OF match data, then hands off to `da9052_device_init()`.
- Risks: probe depends on correct match data population; if OF matching failed and `id` stayed NULL the driver aborts. Errata logic is chip-ID sensitive, so wrong `driver_data` would silently change bus behavior.
- Study notes: this file is transport-only; most functional behavior is delegated to core/IRQ files.

## `sources/bpf-next/drivers/mfd/da9052-irq.c`
- Purpose: regmap-backed IRQ controller for DA9052, plus helper wrappers exported to child drivers.
- Important symbols/config: `da9052_irqs[]` maps 32 PMIC interrupt bits across 4 event/mask registers; `da9052_regmap_irq_chip` uses `EVENT_A` as status/ack base and `IRQ_MASK_A` as mask base.
- Dependencies/integration: `da9052_irq_init()` installs the regmap IRQ chip on the parent interrupt and additionally requests virtual IRQ `DA9052_IRQ_ADC_EOM` to complete `da9052->done` for synchronous ADC reads from `da9052-core.c`.
- Risks: `enable_irq_wake(da9052->chip_irq)` is not paired with an explicit disable on exit; helper wrappers assume `irq_data` exists and only validate through `regmap_irq_get_virq()`.
- Study notes: this file is the synchronization bridge for `da9052_adc_manual_read()`.

## `sources/bpf-next/drivers/mfd/da9052-spi.c`
- Purpose: SPI transport driver for the same DA9052-family core.
- Important symbols/config: clones `da9052_regmap_config` then adjusts for SPI framing with `read_flag_mask = 1`, `reg_bits = 7`, `pad_bits = 1`, and single-read/write mode.
- Dependencies/integration: sets SPI mode 0 / 8 bits, initializes regmap with `devm_regmap_init_spi()`, then calls `da9052_device_init()` using the SPI device ID’s `driver_data`.
- Risks: `spi_setup(spi)` return value is ignored; probe assumes `spi_get_device_id(spi)` is valid and does not support OF-based chip typing in this file.
- Study notes: transport differences are confined to regmap bus encoding; all PMIC logic stays in the common core.

## `sources/bpf-next/drivers/mfd/da9055-core.c`
- Purpose: DA9055 PMIC core with regmap access rules, IRQ topology, MFD child registration, and parent-level init/exit.
- Important symbols/config: `da9055_regmap_config` uses `REGCACHE_MAPLE`; `da9055_irqs[]` exposes 5 logical IRQs via 3 event/mask registers; `da9055_devs[]` registers GPIO, regulators, onkey, RTC, hwmon, and watchdog children with per-child IRQ resources.
- Dependencies/integration: depends on `da9055_group_write()` to clear event registers before enabling `regmap_add_irq_chip()`, and on platform data for optional `.init` and `irq_base`.
- Risks: readable/writeable allowlists are nearly identical and mark status/result registers writable, so correctness depends entirely on hardware semantics; `irq_base` fallback to `-1` means virtual IRQ numbering is dynamic.
- Study notes: unlike DA9052, IRQ chip setup is embedded directly in core init rather than split into a separate source file.

## `sources/bpf-next/drivers/mfd/da9055-i2c.c`
- Purpose: minimal I2C front-end for DA9055 PMIC.
- Important symbols/config: only supported device IDs are `"da9055-pmic"` / `"dlg,da9055-pmic"`; comment explicitly warns not to rename IDs because PMIC and codec parts coexist as separate I2C devices.
- Dependencies/integration: allocates `struct da9055`, creates regmap from `da9055_regmap_config`, records parent IRQ, then calls `da9055_device_init()`.
- Risks: transport file has no chip-variant differentiation beyond the single PMIC identity; any future DA9055 transport quirks would need new logic here.
- Study notes: nearly all substantive behavior is centralized in `da9055-core.c`.

## `sources/bpf-next/drivers/mfd/da9062-core.c`
- Purpose: combined core, IRQ, regmap-access, and I2C probe driver for DA9061/DA9062 PMICs.
- Important symbols/config: separate IRQ maps (`da9061_irqs`, `da9062_irqs`), separate `mfd_cell` arrays for IRQ/no-IRQ cases, and separate paged `regmap_config` tables for DA9061 vs DA9062 using `regmap_range_cfg` with page select register `DA9062AA_PAGE_CON`.
- Dependencies/integration: probe chooses chip type from OF/I2C match data, enters two-wire I2C mode by clearing `DA9062AA_TWOWIRE_TO_MASK` when full I2C is available, clears fault log, validates device and variant IDs, optionally programs IRQ polarity from the parent IRQ trigger type, and populates MFD children.
- Risks: `da9062_i2c_remove()` unconditionally calls `regmap_del_irq_chip(i2c->irq, chip->regmap_irq)` even when no IRQ chip may have been added; `da9062_configure_irq_type()` returns an `int`-like regmap status through a `u32` return type; very large manual range tables are easy to desynchronize from datasheets.
- Study notes: good example of regmap paging plus per-variant access tables; DA9061 and DA9062 share a transport/probe path but diverge in child inventory and accessible register map.

## `sources/bpf-next/drivers/mfd/da9063-core.c`
- Purpose: DA9063/DA9063L PMIC core that clears fault logs, initializes IRQs, and instantiates common plus type-specific child devices.
- Important symbols/config: `da9063_common_devs[]` always adds regulators, LEDs, watchdog, hwmon, onkey, vibration; `da9063_devs[]` adds RTC only for `PMIC_TYPE_DA9063`.
- Dependencies/integration: depends on `da9063_irq_init()` and on `da9063->type` being established by the transport layer before `da9063_device_init()`.
- Risks: if `da9063_irq_init()` fails after fault-log clearing, the device is partially touched but not registered; core assumes IRQ is mandatory and propagates failure.
- Study notes: this file is intentionally thin because transport/variant selection lives in `da9063-i2c.c` and IRQ topology in `da9063-irq.c`.

## `sources/bpf-next/drivers/mfd/da9063-i2c.c`
- Purpose: I2C probe and variant-specific regmap selection for DA9063/DA9063L.
- Important symbols/config: performs raw paged I2C reads (`da9063_i2c_blockreg_read()`) before regmap exists, extracts `variant_code`, and then assigns `rd_table`, `wr_table`, and `volatile_table` on a shared `da9063_regmap_config` based on PMIC type and MRC variant.
- Dependencies/integration: after selecting access tables it initializes regmap, optionally forces two-wire I2C mode by clearing `DA9063_TWOWIRE_TO`, reserves a dummy second I2C address, then calls `da9063_device_init()`.
- Risks: `da9063_regmap_config` is a writable static global modified at probe time, so concurrent probes of different variants could race and install the wrong access tables; return value of `devm_i2c_new_dummy_device()` is ignored.
- Study notes: the raw pre-regmap chip-ID read is necessary because register accessibility differs by silicon variant.

## `sources/bpf-next/drivers/mfd/da9063-irq.c`
- Purpose: regmap IRQ controller for DA9063 and DA9063L with variant-specific interrupt inventories.
- Important symbols/config: `da9063_irq_chip` exposes full RTC-related interrupts, while `da9063l_irq_chip` omits alarm/tick for the cut-down device; both use four event registers with `init_ack_masked = true`.
- Dependencies/integration: `da9063_irq_init()` chooses the correct regmap IRQ chip from `da9063->type` and installs it with `devm_regmap_add_irq_chip()`.
- Risks: hard failure when `chip_irq` is absent means no no-IRQ fallback; log message typo `"reguest"` is harmless but shows this path is lightly polished.
- Study notes: logical IRQ numbers are shared between DA9063 and DA9063L, but supported subsets differ.

## `sources/bpf-next/drivers/mfd/da9150-core.c`
- Purpose: DA9150 MFD core over I2C, including QIF side-channel access, regmap wrappers, IRQ setup, and child registration for GPADC/charger/fuel gauge.
- Important symbols/config: paged regmap via `da9150_range_cfg`; exported helpers `da9150_read_qif()`, `da9150_reg_read/write()`, `da9150_set_bits()`, `da9150_bulk_read/write()`; regmap IRQ chip spans 4 event/mask registers.
- Dependencies/integration: probe creates normal regmap, derives a secondary QIF I2C address from `DA9150_CORE2WIRE_CTRL_A`, registers that as a dummy client, optionally injects platform data into the fuel-gauge MFD cell, then enables IRQ and child devices.
- Risks: `da9150_reg_read()` returns a `u8` even when `regmap_read()` fails, so callers can consume a bogus value after only logging an error; `da9150_devs[]` is a writable global mutated per-probe with `platform_data`, which is risky if multiple devices exist.
- Study notes: QIF raw read/write functions deliberately use separate STOP/START transactions because the hardware rejects repeated-start style access.

## `sources/bpf-next/drivers/mfd/db8500-prcmu-regs.h`
- Purpose: register-offset and bitfield header for the DB8500 PRCMU MMIO block.
- Important symbols/config: defines mailbox/TCDM register layout, PLL and clock-management fields, wakeup bits, reset controls, DSI PLL controls, and helper macro `BITS(_start, _end)`.
- Dependencies/integration: consumed heavily by `db8500-prcmu.c` for low-level MMIO, mailbox protocol, and clock-rate calculations.
- Risks: contains duplicated macro names like `PRCM_PLLDSI_LOCKP` and `PRCM_APE_SOFTRST`, which can hide edits and make review error-prone.
- Study notes: many macros are offsets while others are absolute `prcmu_base + offset` expressions; code using them must know which style it is touching.

## `sources/bpf-next/drivers/mfd/db8500-prcmu.c`
- Purpose: central PRCMU driver for DB8500/Ux500 SoCs, covering mailbox protocol with firmware, clocks/PLLs, wakeups/IRQs, power domains, ABB I2C proxying, watchdog/temp-sense control, and MFD child creation.
- Important symbols/config: per-mailbox state machines `mb0_transfer`..`mb5_transfer`; global MMIO bases `prcmu_base`/`tcdm_base`; exported APIs like `db8500_prcmu_request_clock()`, `prcmu_clock_rate()`, `db8500_prcmu_set_arm_opp()`, `prcmu_abb_read/write()`, `prcmu_ac_wake_req()`, and reset/watchdog helpers.
- Dependencies/integration: depends on DT memory regions `"prcmu"` and `"prcmu-tcdm"`, threaded parent IRQ, custom IRQ domain for PRCMU wakeups, regulator child devices, AB8500 child discovery, and a firmware mailbox ABI encoded in TCDM offsets.
- Risks: many operations busy-wait on mailbox bits or hardware semaphores, sometimes without timeout; state is mostly global/static and assumes a single PRCMU instance; early-init temporary remap plus later probe remap increases ordering complexity; mailbox protocol correctness is spread across many magic offsets and hand-coded ACK parsers.
- Study notes: this is both an MFD core and a SoC services library; the most important conceptual split is mailbox-driven firmware RPCs versus direct PRCM MMIO clock/PLL programming.

## `sources/bpf-next/drivers/mfd/dln2.c`
- Purpose: USB MFD core for the Diolan DLN-2 adapter, providing a request/response transport plus event dispatch to GPIO/I2C/SPI/ADC child drivers.
- Important symbols/config: DLN2 packet header/response structs; per-module receive-slot machinery (`dln2_mod_rx_slots`) keyed by `handle` and `echo`; `dln2_transfer()` is the exported synchronous request API; `dln2_devs[]` defines four hotplug MFD children.
- Dependencies/integration: uses bulk USB URBs for RX, bulk messages for TX, ACPI match data per child, and callback registration via `dln2_register_event_cb()` for asynchronous events on handle `DLN2_HANDLE_EVENT`.
- Risks: `dln2_rx()` invokes event callbacks while holding `event_cb_lock`, so callbacks must not sleep and can elongate interrupt-like processing; transport completion depends on matching `handle` and `echo`, so malformed firmware traffic can strand waiters until timeout.
- Study notes: normal responses are held by not resubmitting the matching RX URB until the waiter consumes it; disconnect/suspend first flips `disconnect`, completes waiters, waits for in-flight transfers, then kills URBs.

## `sources/bpf-next/drivers/mfd/ene-kb3930.c`
- Purpose: I2C MFD core for the ENE KB3930 embedded controller, with EC RAM regmap access and optional system power-off/restart integration.
- Important symbols/config: custom regmap callbacks tunnel EC RAM reads/writes through `EC_RAM_IN/OUT` and `EC_DATA_IN`; `ariel_ec_cells[]` adds LED and power children for model `'J'`; power control toggles two GPIOs in `kb3930_off()`.
- Dependencies/integration: depends on SMBus word transactions, optional `off-gpios` plus `system-power-controller` DT property, and global restart / `pm_power_off` hooks.
- Risks: uses global singleton `kb3930_power_off` and global power-off hooks, so multi-device scenarios are not modeled; power-off/restart path loops forever bit-banging GPIOs and assumes the EC will eventually take over.
- Study notes: only Dell Ariel model `'J'` is accepted; other EC models are rejected before child creation.

## `sources/bpf-next/drivers/mfd/exynos-lpass.c`
- Purpose: MFD/regmap wrapper for the Exynos Low Power Audio Subsystem top block.
- Important symbols/config: `exynos_lpass_reg_conf` exposes a 32-bit top-SFR regmap; `exynos_lpass_enable()` unmasks a subset of interrupts and performs block-level software resets for I2S/DMA/MEM/UART.
- Dependencies/integration: needs memory resource 0, clock `"sfr0_ctrl"`, runtime PM, and child devices discovered via `devm_of_platform_populate()`.
- Risks: `clk_prepare_enable()` and `regmap_read()` return values are ignored in enable/reset paths; driver assumes runtime PM state and hardware reset sequencing are always successful.
- Study notes: this is a pure parent/clock/reset container; child IP drivers consume the populated DT children rather than MFD cell tables.

## `sources/bpf-next/drivers/mfd/ezx-pcap.c`
- Purpose: SPI MFD driver for Motorola PCAP2, exposing register I/O, IRQ fanout, and queued ADC conversions.
- Important symbols/config: exported register helpers `ezx_pcap_read/write/set_bits()`; custom IRQ chip maps PCAP internal sources onto a Linux IRQ base; ADC engine uses an 8-entry ring of `pcap_adc_request` and completion via the ADCDONE IRQ.
- Dependencies/integration: requires board-supplied `pcap_platform_data` for IRQ base, GPIO line, config flags, child subdevice list, and optional board init hook; child devices are created manually as `platform_device`s.
- Risks: driver sets a chained handler on `spi->irq` in probe but remove path does not explicitly clear that parent chained handler; IRQ masking state `pcap->msr` is updated asynchronously through workqueue writes, so ordering is hardware-sensitive.
- Study notes: ADC requests are strictly serialized; the queue stores callback/data and triggers the next conversion from the IRQ handler after freeing the completed request.

## `sources/bpf-next/drivers/mfd/fsl-imx25-tsadc.c`
- Purpose: MFD core for the i.MX25 touchscreen/ADC block, providing regmap, internal IRQ domain, clock divider setup, and child population.
- Important symbols/config: `mx25_tsadc_regmap_config` is simple 32-bit stride-4 MMIO; chained parent IRQ demuxes `MX25_TGSR_GCQ_INT` and `MX25_TGSR_TCQ_INT` into a two-line domain.
- Dependencies/integration: needs `"ipg"` clock, one MMIO resource, one parent IRQ, and DT child nodes populated via `devm_of_platform_populate()`.
- Risks: clock rate is used to compute divider before any explicit clock prepare/enable in this file; IRQ domain uses fixed hwirq indices `0` and `1`, so children must match that convention.
- Study notes: setup programs the ADC clock to stay below 1.75 MHz and leaves the block in power-save mode with internal reference enabled.

## `sources/bpf-next/drivers/mfd/gateworks-gsc.c`
- Purpose: I2C MFD core for the Gateworks System Controller, exposing regmap access, IRQs, sysfs status, and timed powerdown control.
- Important symbols/config: custom regmap bus retries SMBus byte accesses up to `I2C_RETRIES`; `gsc_irq_chip` maps one IRQ-status register; sysfs attributes expose `fw_version`, `fw_crc`, and writable `powerdown`.
- Dependencies/integration: uses one primary I2C address plus a dummy HWMON address (`GSC_HWMON`), parent IRQ with `devm_regmap_add_irq_chip()`, and DT children via `devm_of_platform_populate()`.
- Risks: `gsc_write()` and `gsc_read()` always return `0` even if all retries failed, so regmap callers can silently see success and stale/garbage data; sysfs powerdown path ignores conversion/write failures after `kstrtol()`.
- Study notes: `gsc_powerdown()` writes a little-endian 32-bit delay into `GSC_TIME_ADD` then arms sleep bits in `GSC_CTRL_1`.

## `sources/bpf-next/drivers/mfd/hi6421-pmic-core.c`
- Purpose: MMIO MFD core for HiSilicon HI6421-family PMICs.
- Important symbols/config: one shared regmap config with 32-bit bus addresses / 8-bit values; OF match data selects `HI6421` vs `HI6421_V530`; child tables differ only in regulator driver name.
- Dependencies/integration: initializes regmap with `devm_regmap_init_mmio_clk()`, conditionally programs HI6421 over-current debounce bits, then registers regulator child devices with `devm_mfd_add_devices()`.
- Risks: the HI6421 debounce `regmap_update_bits()` result is ignored before continuing; there is no interrupt or fault handling in this core, so child drivers rely only on raw register access.
- Study notes: this file is narrowly scoped to picking the correct regulator subdriver and a small amount of PMIC-specific setup.

## `sources/bpf-next/drivers/mfd/hi6421-spmi-pmic.c`
- Purpose: SPMI MFD core for HiSilicon Hi6421v600-style PMICs.
- Important symbols/config: `regmap_config` uses 16-bit register addresses, 8-bit values, and `fast_io`; two children are created: `"hi6421v600-irq"` and `"hi6421v600-regulator"`.
- Dependencies/integration: probe builds an SPMI regmap with `devm_regmap_init_spmi_ext()`, stores it as device drvdata, then registers children.
- Risks: no chip-ID/version validation is done here; correct compatible string is the only gating.
- Study notes: this is the SPMI sibling of the MMIO-backed HI6421 cores, with essentially no logic beyond regmap exposure and child instantiation.

## `sources/bpf-next/drivers/mfd/hi655x-pmic.c`
- Purpose: platform/MMIO MFD core for HiSilicon HI655x PMICs with regmap IRQ support.
- Important symbols/config: `hi655x_irq_chip` exposes eight IRQ bits from one status/mask register; `hi655x_pmic_devs[]` adds powerkey, regulator, and clock children; version register is validated against `PMU_VER_START..PMU_VER_END`.
- Dependencies/integration: probe maps MMIO, creates regmap, clears local IRQ state, acquires optional `"pmic"` GPIO, converts it to an IRQ for `regmap_add_irq_chip()`, and passes the regmap IRQ domain to `mfd_add_devices()`.
- Risks: GPIO is acquired with `devm_gpiod_get_optional()`, but `gpiod_to_irq(pmic->gpio)` is used unconditionally later, so a missing GPIO path looks unsafe; local IRQ clear happens before parent IRQ chip installation, which assumes hardware tolerates blind clearing.
- Study notes: this file couples version gating with IRQ domain setup; the powerkey child receives three named IRQ resources (`down`, `up`, `hold 4s`).
