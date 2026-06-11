## `sources/bpf-next/drivers/mfd/twl6030-irq.c`
Purpose: MFD-side interrupt demultiplexer for TWL6030/TWL6032 PMICs. It reads the PIH interrupt status bytes over I2C, maps set bits to nested Linux IRQs, and manages suspend/wake behavior for the parent IRQ.

Important symbols/configuration:
- `TWL6030_NR_IRQS` limits the linear IRQ domain to 20 Linux child IRQs even though the status space is 24 bits wide.
- `twl6030_interrupt_mapping[]` and `twl6032_interrupt_mapping[]` translate PIH status bits into module interrupt offsets; the DT match table selects one mapping via `.data`.
- `struct twl6030_irq` holds parent IRQ state, wake accounting (`wakeirqs`), notifier, dummy `irq_chip`, and `irq_domain`.
- `twl6030_irq_thread()` is the threaded top-level handler; it burst-reads `REG_INT_STS_A..C`, rewrites unreliable VBUS indication, calls `irq_find_mapping()` plus `handle_nested_irq()`, then clears status with a single-byte write.
- `twl6030_interrupt_mask()` / `twl6030_interrupt_unmask()` are exported helpers for child code to modify PIH mask registers.

Dependencies and integration role:
- Depends on TWL core I2C helpers (`twl_i2c_read*`, `twl_i2c_write*`), Linux IRQ domain APIs, PM notifier APIs, and OF matching.
- Acts as the IRQ root for TWL child devices: children receive mapped nested IRQs while this file owns the physical interrupt line and suspend/wake policy.

Risks:
- `twl6030_exit_irq()` calls `free_irq(twl6030_irq->twl_irq, NULL)` although registration used `twl6030_irq` as `dev_id`; that mismatch is visible here.
- The 24-bit status space vs `TWL6030_NR_IRQS == 20` means some mapping-table entries cannot be represented in the created domain unless offsets alias into the first 20 hardware IRQ numbers.
- Cleanup is intentionally incomplete: the IRQ domain and child descriptors are leaked by design on remove.
- Mask/unmask helpers read from `REG_INT_STS_A + offset`; correctness depends on external register layout constants.

Study notes:
- Good example of older MFD IRQ fanout before `regmap_irq`.
- Suspend handling is split: child wake requests only increment/decrement an atomic counter; actual `enable_irq_wake()` is deferred to a PM notifier.

## `sources/bpf-next/drivers/mfd/twl6040.c`
Purpose: Core MFD driver for the TWL6040/TWL6041 audio companion chip. It sets up regmap, power sequencing, IRQ handling, regulators/clocks/GPIOs, and spawns child devices for codec, vibra, GPO, and PDM clock.

Important symbols/configuration:
- `twl6040_defaults[]` and `twl6040_regmap_config` define the regcache model, readable/volatile/writeable rules, and cached defaults.
- `twl6040_patch[]` programs `TWL6040_REG_ACCCTL` to select I2C access mode, interrupt clear behavior, and fast I2C.
- Power sequencing is split between `twl6040_power_up_manual()` / `twl6040_power_down_manual()` and GPIO-driven `twl6040_power_up_automatic()`.
- `twl6040_power()` is the exported refcounted power API; it gates `clk32k`, toggles `audpwron` or manual registers, syncs regcache after power-up, and marks cache-only on power-down.
- `twl6040_set_pll()` exports PLL selection logic for LPPLL/HPPLL and manages `mclk` when switching to HPPLL.
- `twl6040_irq_chip` plus `regmap_add_irq_chip()` derive child virqs from `INTID/INTMR`.

Dependencies and integration role:
- Depends on I2C, regmap, regulator bulk APIs, clocks, GPIO descriptors, DT child discovery, and MFD core.
- Integrates as the parent device for ASoC codec and optional vibra input support, presenting subsystem-specific child devices with per-child IRQ resources.

Risks:
- `regmap_register_patch()` return value is ignored.
- `clk_prepare_enable(twl6040->mclk)` in `twl6040_set_pll()` is not error-checked.
- Many `twl6040_reg_read()` results are stored into `u8` in shutdown/PLL paths; negative errors would be truncated if reads fail.
- Automatic power-up is revision-gated, but revision read failure only aborts after supplies are already enabled; rollback is handled, but sequencing sensitivity is high.
- Child resources are backed by static arrays (`twl6040_vibra_rsrc`, `twl6040_codec_rsrc`), so probe assumes only one active instance or non-conflicting reuse semantics.

Study notes:
- This file is a solid example of MFD power management plus `regcache_cache_only()` / `regcache_sync()` usage around hard power loss.
- The exported register/bit helpers form a small ABI for codec/vibra child drivers.

## `sources/bpf-next/drivers/mfd/ucb1x00-assabet.c`
Purpose: Small machine-specific companion driver for UCB1x00 on Assabet. It exposes three ADC-backed sysfs attributes and registers a `gpio-keys` child for six GPIO-backed buttons.

Important symbols/configuration:
- `UCB1X00_ATTR()` macro generates read-only device attributes `vbatt`, `vcharger`, and `batt_temp`, each wrapping `ucb1x00_adc_enable()`, `ucb1x00_adc_read()`, and `ucb1x00_adc_disable()`.
- `ucb1x00_assabet_add()` fills six `gpio_keys_button` entries using `ucb->gpio.base + i`, polling every 50 ms.
- `ucb1x00_assabet_driver` plugs into the UCB1x00 core’s private driver registry via `ucb1x00_register_driver()`.

Dependencies and integration role:
- Depends on the UCB1x00 core APIs and gpiolib/input platform data APIs.
- It is not a standalone bus driver; it is a leaf client layered on the internal `ucb1x00_driver` registration mechanism from `ucb1x00-core.c`.

Risks:
- `platform_device_register_data()` result is stored in `dev->priv`, but errors are not checked before creating sysfs files.
- `device_create_file()` return values are ignored; partial sysfs setup failures are silent.
- Button GPIO numbering assumes `ucb->gpio.base` is valid and contiguous.

Study notes:
- This is an example of older board-specific MFD client code: direct sysfs attributes, static button tables, and no DT/ACPI discovery.

## `sources/bpf-next/drivers/mfd/ucb1x00-core.c`
Purpose: Core driver for the UCB1x00/UCB1300 family over the MCP bus. It centralizes register access, GPIO handling, ADC serialization, interrupt demultiplexing, suspend/resume coordination, and registration of internal child drivers.

Important symbols/configuration:
- Global lists `ucb1x00_drivers` and `ucb1x00_devices` plus `ucb1x00_mutex` implement a private bus-like matching layer.
- Exported IO API: `ucb1x00_io_set_dir()`, `ucb1x00_io_write()`, `ucb1x00_io_read()`.
- Exported ADC API: `ucb1x00_adc_enable()`, `ucb1x00_adc_read()`, `ucb1x00_adc_disable()`. ADC use is mutex-serialized and assumes callers operate in sleepable context.
- IRQ core:
  - `ucb1x00_irq()` is the chained parent handler reading `UCB_IE_STATUS` and dispatching `generic_handle_irq()` for 16 child lines.
  - `ucb1x00_irqchip` exposes mask/unmask/type/wake operations backed by `irq_mask`, `irq_ris_enbl`, `irq_fal_enbl`, and `irq_wake`.
  - `ucb1x00_detect_irq()` actively probes which system IRQ the chip is wired to by triggering an ADC interrupt.
- Probe path allocates 16 Linux IRQ descriptors, optionally registers a 10-line gpiochip, and instantiates already-registered `ucb1x00_driver` clients.

Dependencies and integration role:
- Depends on MCP bus support, IRQ core/chained IRQ APIs, gpiolib, PM ops, and its public header.
- Serves as the parent transport/service layer for board/client drivers like the Assabet helper and touchscreen driver.

Risks:
- `ucb1x00_adc_read()` spins with `schedule_timeout(1)` until conversion completes and has no explicit timeout or signal/error path.
- Internal child-driver registration ignores failures in `ucb1x00_register_driver()` / probe loops; list iteration does not aggregate/report per-child failures.
- IRQ probing is intrusive and hardware-specific by nature.
- Suspend/resume restores selected state, but register persistence assumptions are platform-reset dependent.

Study notes:
- This file predates modern MFD frameworks in style; it effectively implements a custom subdevice bus.
- Locking split matters: `adc_mutex` serializes ADC sessions, `io_lock` protects cached GPIO state, `irq_lock` protects child interrupt masks/types.

## `sources/bpf-next/drivers/mfd/ucb1x00-ts.c`
Purpose: Input driver for resistive touchscreens attached to UCB1x00 chips. It uses the UCB ADC and touchscreen control register to sample X, Y, and pressure, then reports Linux input events.

Important symbols/configuration:
- `struct ucb1x00_ts` carries the input device, parent `ucb1x00`, IRQ/thread state, calibration-like `x_res`/`y_res`, and `adcsync` mode.
- Sampling helpers:
  - `ucb1x00_ts_mode_int()` configures pen-detect interrupt mode.
  - `ucb1x00_ts_read_pressure()`, `ucb1x00_ts_read_xpos()`, `ucb1x00_ts_read_ypos()`, `ucb1x00_ts_read_xres()`, `ucb1x00_ts_read_yres()` drive panel plates and issue ADC reads.
  - Several paths special-case `machine_is_collie()` and `COLLIE_TC35143_GPIO_TBL_CHK`.
- `ucb1x00_thread()` is the worker kthread: wait for pen IRQ, read coordinates/pressure under ADC lock, report events, and re-enable IRQs.
- `module_param(adcsync, int, 0444)` selects synchronous ADC conversions when hardware wiring supports LCD sync.

Dependencies and integration role:
- Depends on the UCB1x00 core exported ADC/register helpers, Linux input subsystem, kthreads/freezer support, and legacy machine-specific headers.
- Registers as another internal `ucb1x00_driver` child under the UCB core.

Risks:
- Touch filtering is intentionally absent; noisy/raw samples are sent directly to userspace.
- The pen-down logic is polarity/platform dependent and partly hard-coded via `machine_is_collie()`.
- `ABS_PRESSURE` is declared with min/max `0,0`, so pressure is reported but not scaled meaningfully in input metadata.
- Open path samples `x_res`/`y_res` twice across lifecycle; these values are used as ABS axis maxima and may vary with hardware/conditions.

Study notes:
- This shows an older input-driver pattern: IRQ merely wakes a kthread, and the kthread owns slow ADC transactions.
- The comment block makes the analog timing assumptions explicit; the repeated `udelay(55)`s are hardware-settling delays, not arbitrary sleeps.

## `sources/bpf-next/drivers/mfd/upboard-fpga.c`
Purpose: MFD core for the UP Board FPGA, exposing a GPIO-bitbanged register interface, firmware identification, and child devices for pinctrl and LEDs.

Important symbols/configuration:
- Bit-level protocol constants: `UPBOARD_ADDRESS_SIZE`, `UPBOARD_REGISTER_SIZE`, `UPBOARD_READ_FLAG`.
- `upboard_fpga_read()` / `upboard_fpga_write()` implement a custom serial protocol by toggling `clear`, `strobe`, `datain`, and `dataout` GPIOs.
- Two `regmap_config`s (`upboard_up_regmap_config`, `upboard_up2_regmap_config`) differ mainly in allowed register ranges, selected through ACPI match data.
- `upboard_fpga_get_firmware_version()` validates manufacturer ID from `UPBOARD_REG_PLATFORM_ID`, reads firmware version from `UPBOARD_REG_FIRMWARE_ID`, and enforces `UPBOARD_FW_ID_MAJOR_SUPPORTED == 0`.
- `DEVICE_ATTR_RO(upboard_fpga_version)` exposes the parsed firmware version through sysfs.
- `upboard_up_mfd_cells[]` creates `upboard-pinctrl` and `upboard-leds` child devices.

Dependencies and integration role:
- Depends on GPIO descriptors, regmap custom bus callbacks, ACPI match tables, sysfs, and MFD core.
- It is the parent abstraction for FPGA-backed board features; child drivers talk through the regmap rather than bitbanging GPIO themselves.

Risks:
- `devm_regmap_init()` is called before `upboard_fpga_gpio_init()`, so the regmap exists before GPIOs are populated; safe only because no accesses occur before init completes.
- Custom GPIO toggling uses non-sleeping `gpiod_set_value()` / `gpiod_get_value()` and assumes the underlying GPIO provider is suitable for that usage.
- Firmware compatibility is strict on major version only; minor/patch/build are informational.
- Child cell set is fixed to `upboard_up_mfd_cells` for both matched FPGA types.

Study notes:
- Good example of regmap being used on top of a nonstandard transport implemented entirely in software GPIO sequencing.
- The access tables define the hardware-visible ABI for child drivers more clearly than the probe logic does.

## `sources/bpf-next/drivers/mfd/vexpress-sysreg.c`
Purpose: MFD wrapper for Versatile Express system registers, splitting a miscellaneous MMIO sysreg block into smaller GPIO-style child devices plus a syscfg device.

Important symbols/configuration:
- Register offsets define the sysreg layout (`SYS_LED`, `SYS_MCI`, `SYS_FLASH`, `SYS_MISC`, etc.).
- Software nodes and property tables assign labels and `ngpios` metadata to three `basic-mmio-gpio` child cells.
- `vexpress_sysreg_cells[]` maps:
  - `SYS_LED` to an 8-GPIO child,
  - `SYS_MCI` to a 2-GPIO child,
  - `SYS_FLASH` to a 1-GPIO child,
  - `SYS_MISC..+0x4c` to `vexpress-syscfg`.
- `vexpress_sysreg_probe()` also creates a duplicate in-driver `gpio_generic_chip` for `SYS_MCI` “for compatibility with older trees”.

Dependencies and integration role:
- Depends on MMIO mapping, gpiolib generic MMIO helpers, OF platform matching, software nodes/property entries, and MFD core.
- Acts as a simple partitioning layer over a monolithic register block so generic child drivers can bind to subsets.

Risks:
- The duplicate `SYS_MCI` exposure means two Linux GPIO interfaces can target the same register region; this is deliberate for compatibility but easy to misread.
- `devm_ioremap()` is used directly from the MEM resource start/size; there is no `devm_platform_ioremap_resource()` style validation wrapper here.
- Static `mfd_cell` resource initializers bake offsets and sizes into the driver; portability depends entirely on the shared sysreg layout.

Study notes:
- This is a compact example of using software nodes to retrofit child-device properties without DT subnodes.
- The file does almost no policy beyond carving resources and delegating to generic helpers.

## `sources/bpf-next/drivers/mfd/viperboard.c`
Purpose: USB MFD core for the Nano River viperboard. It identifies the board, reads firmware version bytes over vendor control transfers, and hotplugs child devices for GPIO, I2C, and ADC.

Important symbols/configuration:
- `vprbrd_table[]` matches USB VID:PID `2058:1005`.
- `vprbrd_devs[]` defines three child MFD cells: `viperboard-gpio`, `viperboard-i2c`, and `viperboard-adc`.
- `vprbrd_probe()` allocates `struct vprbrd`, initializes a mutex, stores USB device/interface state, reads major and minor version via `usb_control_msg()`, logs version/bus/address, then calls `mfd_add_hotplug_devices()`.

Dependencies and integration role:
- Depends on USB core and MFD core, with child feature drivers expected to consume the shared `struct vprbrd` state from the parent device.
- Serves as the transport/control-plane parent for multiple USB-exposed board functions.

Risks:
- `dev_set_drvdata(&vb->pdev.dev, vb)` is suspicious in isolation because `vb->pdev` is not initialized anywhere visible here.
- Version reads tolerate short/failed control messages by simply leaving `version` partially zeroed and continuing.
- On `mfd_add_hotplug_devices()` failure, the driver frees `vb` but does not clear interface data first; disconnect likely never runs in that failed path, but state ownership is delicate.

Study notes:
- This is a minimal USB-backed MFD parent: no explicit PM, no shared transfer helpers yet, just enough board identity and child enumeration.

## `sources/bpf-next/drivers/mfd/vx855.c`
Purpose: PCI MFD stub for the VIA VX855 chipset that carves out GPIO-related PMIO register windows and registers a `vx855_gpio` child.

Important symbols/configuration:
- `VX855_CFG_PMIO_OFFSET` is the PCI config word holding the PMIO base.
- `vx855_gpio_resources[]` contains two IO resources later filled with GPI/GPO register ranges.
- `vx855_cells[]` registers one child named `vx855_gpio` with `ignore_resource_conflicts = true`.
- `vx855_probe()` enables the PCI device, reads/masks the PMIO base, computes GPI/GPO register resource ranges, and calls `mfd_add_devices()`.

Dependencies and integration role:
- Depends on PCI config space access and MFD core.
- It is effectively a bridge from a multifunction southbridge-like PCI function to a platform-style GPIO child driver.

Risks:
- `vx855_probe()` always returns `-ENODEV` after attempting child creation so legacy non-platform drivers can still bind; this is intentional but non-obvious and means the parent probe never “sticks”.
- Because probe returns failure after `mfd_add_devices()`, lifetime/ownership behavior depends on how the core treats side effects before a failed probe.
- Resource-conflict ignoring is explicit; consumers must tolerate overlapping PMIO ownership.

Study notes:
- This is a compatibility-oriented MFD pattern rather than a normal successful parent bind.
- The file’s main ABI contribution is the exact IO offsets passed to the child GPIO driver.

## `sources/bpf-next/drivers/mfd/wcd934x.c`
Purpose: Slimbus MFD core for Qualcomm WCD934x audio codec hardware. It powers the device, initializes a ranged regmap, sets up regmap-backed IRQs, and registers codec/GPIO/SoundWire child devices.

Important symbols/configuration:
- `wcd934x_devices[]` creates children `wcd934x-codec`, `wcd934x-gpio`, and `wcd934x-soundwire`.
- `WCD934X_REGMAP_IRQ_REG` macro expands concise `regmap_irq` entries with edge-both trigger metadata.
- `wcd934x_regmap_irq_chip` maps status/mask/ack/config registers for four interrupt register banks.
- `wcd934x_ranges[]` and `wcd934x_regmap_config` define a windowed 16-bit-address/8-bit-value regmap using selector register paging.
- `wcd934x_bring_up()` reads chip ID bytes, logs them, and writes a fixed power/reset startup sequence.
- `wcd934x_slim_status_up()` performs regmap init on SLIMbus status-up, then bring-up, IRQ chip registration, and MFD child creation.

Dependencies and integration role:
- Depends on SLIMbus, clocks, regulators, optional reset GPIO, regmap, OF IRQ lookup, and MFD core.
- Parent driver owns power and interrupt infrastructure; codec/GPIO/SoundWire functionality is delegated to children created only after SLIM link-up.

Risks:
- In `wcd934x_slim_probe()`, the `of_irq_get()` failure path calls `dev_err_probe(ddata->dev, ...)` before `ddata->dev` is assigned; only `dev` is initialized there.
- `regulator_bulk_get()` / `regulator_bulk_enable()` are non-devm and only explicitly disabled on one error path plus remove.
- `wcd934x_bring_up()` ignores return values from most `regmap_write()` calls.
- `SLIM_DEVICE_STATUS_DOWN` only removes MFD children; it does not visibly tear down IRQ chip or regmap state here.

Study notes:
- Status-driven initialization is central: actual register access and child enumeration happen on `SLIM_DEVICE_STATUS_UP`, not in `.probe()`.
- The ranged regmap is the key hardware abstraction for understanding all downstream WCD934x drivers.

## `sources/bpf-next/drivers/mfd/wm5102-tables.c`
Purpose: Pure data/support file for WM5102/Arizona-family devices. It provides silicon revision patch tables, regmap IRQ chip descriptions, large register-default tables, and SPI/I2C regmap configurations.

Important symbols/configuration:
- `wm5102_reva_patch[]` / `wm5102_revb_patch[]` are revision-specific bypass-write patch sequences.
- `wm5102_patch(struct arizona *arizona)` selects the patch based on `arizona->rev` and applies it with `regmap_multi_reg_write_bypassed()`.
- `wm5102_aod` and `wm5102_irq` define two `regmap_irq_chip`s: one for always-on-domain wake events, one for the main five-register interrupt bank.
- `wm5102_reg_default[]` is a very large reset/default cache table spanning clocks, mixers, AIFs, Slimbus, DSP, EQ/DRC, GPIO, interrupts, and more.
- `wm5102_readable_register()` and `wm5102_volatile_register()` encode the register access policy, including several large memory-mapped address windows.
- `wm5102_spi_regmap` vs `wm5102_i2c_regmap` differ mainly in SPI `pad_bits = 16`; both export the same readable/volatile/default metadata.

Dependencies and integration role:
- Depends on Arizona core/register headers and regmap infrastructure.
- This file is shared infrastructure consumed by parent bus drivers and functional children elsewhere; it defines much of the software-visible register ABI.

Risks:
- The access-policy functions are huge manually maintained switch statements; omissions or stale ranges would cause subtle regmap cache or access bugs.
- Patch contents are opaque magic values; correctness depends on matching silicon revision precisely.
- Default table size makes drift against hardware documentation a maintenance risk.

Study notes:
- This is primarily a reference file: study it to understand register layout, default cache assumptions, and interrupt topology before reading functional WM5102 drivers.
- The SPI/I2C regmap configs are the most reusable interface here; nearly everything else is static data feeding regmap and Arizona core logic.
