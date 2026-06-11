## `sources/bpf-next/drivers/mfd/wm5110-tables.c`
- Purpose: data-heavy support file for WM5110/Arizona MFD bring-up. It supplies revision-specific register patches, IRQ topology descriptions, register defaults, ADSP memory classification, readable/volatile register policy, and bus-specific `regmap_config`.
- Important symbols/config: `wm5110_patch()` selects `wm5110_reva_patch`/`revb`/`revd`/`reve` from `arizona->rev`; `wm5110_aod`, `wm5110_irq`, and `wm5110_revd_irq` describe normal vs AOD vs rev-D+ IRQ layouts; `wm5110_spi_regmap` uses 32-bit regs plus `pad_bits = 16`, while `wm5110_i2c_regmap` omits pad bits; `WM5110_MAX_REGISTER` bounds regmap access.
- Dependencies/integration: depends on `struct arizona`, regmap/regmap-irq, and the Arizona register/IRQ macro namespace from `<linux/mfd/arizona/...>` plus local `"arizona.h"`. Other WM5110 bus/core code will import the exported patch/IRQ/regmap symbols.
- Risks: very large literal tables and giant whitelist switches are brittle to datasheet or revision changes; revision handling is asymmetric (`case 3` gets `revd`, everything else past rev B falls to `reve`); rev-D IRQs change both mask macros and register count; ADSP memory windows differ by silicon revision, so wrong `rev` means regcache/access policy bugs.
- Study notes: the file is mostly declarative; the logic worth tracking is the coupling between silicon revision, ADSP address windows, IRQ map shape, and regcache readability/volatility rules.

## `sources/bpf-next/drivers/mfd/wm831x-auxadc.c`
- Purpose: AUXADC service layer for WM831x PMICs, with both interrupt-driven and polled conversion paths behind a common `wm831x->auxadc_read` callback.
- Important symbols/config: `struct wm831x_auxadc_req` queues pending IRQ-backed reads; `wm831x_auxadc_read_irq()` enables the converter, marks the source active, waits up to 500 ms, and returns `req->val`; `wm831x_auxadc_read_polled()` does a single-source conversion with `msleep(20)` and interrupt-status polling; `wm831x_auxadc_read_uv()` converts raw counts by multiplying by `1465`.
- Dependencies/integration: uses `wm831x_set_bits()`, `wm831x_reg_read()/write()`, `wm831x_irq()`, the PMIC IRQ/mask macros, a request list protected by `wm831x->auxadc_lock`, and installs its handler from `wm831x_auxadc_init()`.
- Risks: IRQ mode queues the request before all hardware enable steps succeed, so cleanup correctness depends on the shared `out` path; multiple waiters on the same input all complete with the same sample; the polled path hardcodes timing and only checks one status bit; several hardware disable/ack writes ignore return codes.
- Study notes: input decoding special-cases source `14` to `WM831X_AUX_CAL`; the IRQ path keeps conversions multiplexed via `auxadc_active`, while the polled path assumes exclusive single-source use.

## `sources/bpf-next/drivers/mfd/wm831x-core.c`
- Purpose: WM831x core MFD layer. It defines register access policy, serialized regmap helpers, silicon identification, feature flags by variant/revision, child-device resource tables, suspend/shutdown hooks, and device initialization.
- Important symbols/config: `wm831x_isinkv_values[]` exports current-sink step values; `wm831x_reg_lock()/unlock()` manipulate the security key and `wm831x->locked`; `wm831x_regmap_config` defines 16-bit reg/value accesses with maple cache; `wm831x_device_init()` probes IDs/revision, seeds capability flags, applies pdata callbacks/default GPIO config, initializes IRQ/AUXADC/OTP, and instantiates MFD cells.
- Dependencies/integration: central dependency point for bus drivers (`wm831x-i2c.c`, `wm831x-spi.c`) and subfunctions (`irq`, `auxadc`, `otp`, regulators, RTC, GPIO, touch, power, watchdog). Child resources are wired with `mfd_add_devices()`.
- Risks: lock/unlock comments are internally inconsistent with implementation; many pdata-driven writes and some optional child adds ignore errors; device tables are duplicated per variant, so maintenance drift is easy; touch child creation return values are not checked; runtime behavior depends heavily on correctly reported `wm831x->type` and hardware IDs.
- Study notes: the key architectural split is bus-specific regmap setup outside this file, then `wm831x_device_init()` doing all common silicon detection and child enumeration.

## `sources/bpf-next/drivers/mfd/wm831x-i2c.c`
- Purpose: thin I2C transport/binding layer for WM831x devices.
- Important symbols/config: `wm831x_i2c_probe()` resolves the variant from `i2c_get_match_data()`, allocates `struct wm831x`, initializes regmap with `wm831x_regmap_config`, copies platform data, then calls `wm831x_device_init()`; `wm831x_pm_ops` wires `.suspend` and `.poweroff`.
- Dependencies/integration: depends directly on `wm831x_of_match`, `wm831x_regmap_config`, and `wm831x_device_init()` from the core file; uses devm allocation/regmap lifetime management.
- Risks: no explicit remove path is visible here, so cleanup relies on devm plus core teardown; probe fails hard if match data is missing even if the I2C ID matched unexpectedly.
- Study notes: this file contains no hardware policy beyond bus binding; all functional behavior lives in the shared core.

## `sources/bpf-next/drivers/mfd/wm831x-irq.c`
- Purpose: nested IRQ controller implementation for WM831x PMIC interrupts, including GPIO IRQ type programming and top-level threaded dispatch.
- Important symbols/config: `wm831x_irqs[]` maps logical IRQs to primary interrupt bits, status register offsets, and masks; `wm831x_irq_chip` implements mask/unmask/type ops; `wm831x_irq_thread()` reads `WM831X_SYSTEM_INTERRUPTS`, lazily reads secondary status registers, acknowledges them, and dispatches nested IRQs through an `irq_domain`; `wm831x_irq_init()` masks all sources, creates legacy or linear IRQ domains, programs IRQ output mode, and requests the threaded parent IRQ.
- Dependencies/integration: called from `wm831x_device_init()`, consumed by AUXADC/touch/regulator/GPIO/etc. subdevices via exported IRQ numbers/resources; uses regmap helper wrappers and pdata knobs like `irq_base` and `irq_cmos`.
- Risks: `wm831x_irq_set_type()` only actively configures GPIO IRQs up to `WM831X_IRQ_GPIO_11`, so higher GPIO IRQs are effectively treated as internal-only in this code path; level-trigger emulation only runs when `primary == WM831X_GP_INT`, so mixed GPIO+non-GPIO top-level events can skip the polling loop; IRQ-domain/descriptor cleanup is not visible in `wm831x_irq_exit()`.
- Study notes: touch IRQs are handled as a fast-path outside the generic descriptor loop, and the driver simulates level semantics in software by re-reading `WM831X_GPIO_LEVEL`.

## `sources/bpf-next/drivers/mfd/wm831x-otp.c`
- Purpose: exposes the WM831x unique ID and feeds it into the kernel randomness pool.
- Important symbols/config: `wm831x_unique_id_read()` reads 16 bytes from `WM831X_UNIQUE_ID_1..8`; `unique_id_show()` formats them as `%*phN`; `wm831x_otp_init()` creates the `unique_id` sysfs attribute and calls `add_device_randomness()`.
- Dependencies/integration: depends on core reg-read helpers and is invoked from `wm831x_device_init()` after child registration.
- Risks: `unique_id_show()` returns `0` on read failure instead of propagating an errno; sysfs file creation failure is logged but not fatal; no locking around the ID read is used here.
- Study notes: this is a narrow utility module, not OTP programming logic despite the filename.

## `sources/bpf-next/drivers/mfd/wm831x-spi.c`
- Purpose: thin SPI transport/binding layer for WM831x devices.
- Important symbols/config: `wm831x_spi_probe()` mirrors the I2C probe path, but sets `spi->mode = SPI_MODE_0` and uses `devm_regmap_init_spi()`; `wm831x_spi_pm` also hooks `.freeze`; `wm831x_spi_ids[]` provides non-DT matching.
- Dependencies/integration: uses the shared `wm831x_regmap_config`, `wm831x_of_match`, and `wm831x_device_init()` entry points from the core layer.
- Risks: `wm831x_spi_init()` logs registration failure but always returns `0`, which can hide failed driver registration during init; no explicit `spi_setup()` call is visible after mutating `spi->mode`.
- Study notes: like the I2C file, this is transport glue only; variant logic and child setup remain centralized in `wm831x-core.c`.

## `sources/bpf-next/drivers/mfd/wm8350-core.c`
- Purpose: WM8350-family core MFD support, with regmap wrappers, hardware security lock handling, AUXADC reads, IRQ-assisted ADC completion, silicon identification, and child device registration.
- Important symbols/config: `wm8350_clear_bits()/set_bits()` and read/write/block helpers are exported wrappers over regmap; `wm8350_reg_lock()/unlock()` toggle the hardware security mechanism and `wm8350->unlocked`; `wm8350_read_auxadc()` powers the ADC, configures channel/scale/vref, waits on `auxadc_done`, and returns masked sample data; `wm8350_device_init()` validates IDs/revisions, sets capability limits per silicon, initializes IRQs, requests AUXADC IRQ, runs platform init, unmasks top-level interrupts, and registers child platform devices.
- Dependencies/integration: coordinates with `wm8350-irq.c`, `wm8350-regmap.c`, and child drivers for codec/GPIO/hwmon/power/RTC/watchdog; uses platform data for init hooks and IRQ polarity/base behavior.
- Risks: register lock serialization uses a global `reg_lock_mutex`, so all WM8350 instances share one lock; AUXADC code ignores several write/read error returns and tolerates missing IRQ completion by polling the control bit afterward; child platform-device lifetime/cleanup is not shown here; safety depends on rejecting unknown `mask_rev`/`chip_rev`.
- Study notes: the device-family split is encoded in `mask_rev` plus `chip_rev`, not only the reset ID; WM8350/51/52 capability differences are applied before subdevice registration.

## `sources/bpf-next/drivers/mfd/wm8350-gpio.c`
- Purpose: GPIO configuration helpers for WM8350, wrapping the device’s register-locked pinmux and pin-control fields.
- Important symbols/config: helpers program direction, debounce, function mux, pull-up/down, polarity, and invert; `gpio_set_func()` maps GPIO 0-12 into four `WM8350_GPIO_FUNCTION_SELECT_*` registers; `wm8350_gpio_config()` composes the full configuration sequence and is exported.
- Dependencies/integration: uses core lock/unlock and regmap wrappers from `wm8350-core.c`; relies on GPIO-related register and enum macros from the WM8350 headers.
- Risks: function selection only covers GPIOs 0-12 in visible code; most helper failures are collapsed to `-EIO`, so precise hardware failure causes are lost; configuration is a multi-step sequence without rollback if a later step fails.
- Study notes: protected registers require explicit `wm8350_reg_unlock()/lock()` around direction/function changes, which is why only some helpers manipulate the hardware lock.

## `sources/bpf-next/drivers/mfd/wm8350-i2c.c`
- Purpose: I2C binding layer for WM8350/WM8351/WM8352.
- Important symbols/config: `wm8350_i2c_probe()` allocates `struct wm8350`, initializes regmap with exported `wm8350_regmap`, stores platform data, and delegates to `wm8350_device_init()`; matching is via `wm8350_i2c_id[]`.
- Dependencies/integration: minimal transport glue over the common core/regmap implementation.
- Risks: no DT match table or PM hooks are visible here; all cleanup/error handling depends on core logic and devm-managed allocations.
- Study notes: unlike WM831x, variant selection is deferred to runtime ID reads in the core rather than probe match data.

## `sources/bpf-next/drivers/mfd/wm8350-irq.c`
- Purpose: nested IRQ controller for WM8350-family PMICs.
- Important symbols/config: `wm8350_irqs[]` maps logical IRQs to primary top-level bits, secondary status-register offsets, masks, and an unused `primary_only` field; `wm8350_irq()` is a threaded parent handler that reads clear-on-read status registers and dispatches nested IRQs with `handle_nested_irq()`; `wm8350_irq_chip` provides simple mask/unmask operations backed by cached mask registers; `wm8350_irq_init()` allocates a contiguous IRQ range, sets IRQ polarity from pdata, registers nested descriptors, requests the parent IRQ, and unmasks top-level interrupts.
- Dependencies/integration: used by `wm8350_device_init()` and by subdevices through `irq_base + offset` numbering; interacts with `wm8350_regmap` access semantics because the status registers are clear-on-read.
- Risks: the code uses legacy allocated IRQ descriptors only, with no irqdomain abstraction; `primary_only` is defined in the table but not used in visible dispatch; descriptor cleanup is not shown in `wm8350_irq_exit()`; if IRQ descriptor allocation fails, init degrades to warning/`0` rather than a hard failure.
- Study notes: top-level interrupts are explicitly masked before setup, then sub-masks are read back after writing `0xFFFF` because some bits are unwritable.

## `sources/bpf-next/drivers/mfd/wm8350-regmap.c`
- Purpose: WM8350 regmap metadata file. It centralizes register readability, writability, volatility, and “precious” clear-on-read status handling.
- Important symbols/config: `wm8350_reg_io_map[]` is the core table of per-register access masks; `wm8350_readable()/writeable()/volatile()` turn that metadata into regmap predicates; `wm8350_writeable()` also consults `wm8350->unlocked` to block writes to function-select and charger-control registers while locked; `wm8350_precious()` marks interrupt status registers as special; `wm8350_regmap` sets 8-bit register addresses, 16-bit values, maple cache, and the access callbacks.
- Dependencies/integration: consumed by the WM8350 bus driver and enforced by all higher-level core/GPIO/IRQ code through regmap.
- Risks: access predicates index directly into `wm8350_reg_io_map[]`, so correctness relies on `max_register` protecting bounds; the file contains policy only, so any table error silently skews all register I/O.
- Study notes: this file is the authoritative source for which registers are cacheable vs volatile and which status registers must not be cached due to clear-on-read behavior.

## `sources/bpf-next/drivers/mfd/wm8400-core.c`
- Purpose: compact core/I2C driver for WM8400, mainly to validate the device and register its codec child.
- Important symbols/config: `wm8400_volatile()` marks only interrupt/shutdown status registers volatile; `wm8400_init()` checks `WM8400_RESET_ID == 0x6172`, reads revision from `WM8400_ID`, registers one `wm8400-codec` MFD child, and runs optional `platform_init`; `wm8400_regmap_config` uses 8-bit regs, 16-bit values, maple cache, and only a volatility callback; `wm8400_reset_codec_reg_cache()` reinitializes the regcache.
- Dependencies/integration: uses regmap plus `devm_mfd_add_devices()`; child registration passes the current `struct wm8400` contents as platform data to the codec cell.
- Risks: no readable/writeable restrictions are defined in the visible regmap config; the codec child gets copied platform data rather than a shared live parent struct; no PM/remove hooks are visible; I2C support is compiled conditionally.
- Study notes: this is much narrower than the WM831x/WM8350 cores: it acts mostly as an ID gate and codec-child registrar, not a broad MFD subsystem hub.
