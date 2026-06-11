## `sources/bpf-next/drivers/mfd/lp3943.c`
Purpose: TI/National LP3943 MFD core for a 16-channel LED/GPIO/PWM device. It sets up the shared regmap, exposes helper register accessors, and instantiates PWM and GPIO child devices.

Important symbols/configuration:
- `lp3943_mux_cfg[]` maps each of 16 outputs onto `MUX0..MUX3` register bitfields; this is the key pin-mux metadata shared with children.
- `lp3943_devs[]` creates `lp3943-pwm` and `lp3943-gpio` cells with DT compatibles.
- `lp3943_read_byte`, `lp3943_write_byte`, `lp3943_update_bits` are exported helpers for child drivers.
- `lp3943_regmap_config` is 8-bit/8-bit with `max_register = 0x09`.

Dependencies/integration:
- Depends on I2C, regmap, and MFD core.
- Pulls platform data via `dev_get_platdata()` and stores the mux table in `struct lp3943`.
- Child drivers are expected to use exported helpers plus `lp3943->mux_cfg`.

Risks:
- No device-ID or silicon revision readback; probe assumes the addressed device is correct.
- No explicit IRQ handling or reset sequencing in the core.
- `pdata` and DT are both possible, but this file itself only wires top-level compatibility and child enumeration.

Study notes:
- This is a minimal MFD shell: regmap + shared mux metadata + child registration.
- The exported byte/bit helpers are the ABI surface for other LP3943 subdrivers in-tree.

## `sources/bpf-next/drivers/mfd/lp873x.c`
Purpose: Core MFD driver for TI LP8732/LP8733 PMIC family, mainly to expose regulator and GPIO child devices.

Important symbols/configuration:
- `lp873x_regmap_config` uses 8-bit registers/values and `LP873X_REG_MAX`.
- `lp873x_cells[]` creates `lp873x-regulator` and `lp873x-gpio`.
- `lp873x_probe()` reads `LP873X_REG_OTP_REV` and stores `lp873->rev = otpid & LP873X_OTP_REV_OTP_ID`.

Dependencies/integration:
- Depends on I2C, regmap, MFD.
- OF compatibles are `ti,lp8733` and `ti,lp8732`; I2C ID table is generic `"lp873x"`.
- Uses `mfd_add_devices()`, not devm-managed child add.

Risks:
- No cleanup path is needed only because probe either succeeds or fails before additional allocations; children themselves are non-devm.
- No interrupt setup here, so child drivers cannot rely on core IRQ infrastructure from this file.
- Revision extraction depends entirely on header-defined mask semantics not shown here.

Study notes:
- Very similar pattern to other small PMIC MFD cores: allocate state, init regmap, read revision, publish children.
- Device differentiation is DT-driven, not by runtime silicon ID branching.

## `sources/bpf-next/drivers/mfd/lp87565.c`
Purpose: TI LP87565/LP87524-Q1/LP87561-Q1 family MFD core with optional reset GPIO handling before exposing regulator and GPIO children.

Important symbols/configuration:
- `lp87565_regmap_config` is 8-bit/8-bit with `LP87565_REG_MAX`.
- `of_lp87565_match_table[]` carries `.data` values used to populate `lp87565->dev_type`.
- `lp87565_probe()` optionally toggles `"reset"` GPIO, reads `LP87565_REG_OTP_REV`, stores revision, and registers `lp87565-q1-regulator` and `lp87565-q1-gpio`.

Dependencies/integration:
- Depends on I2C, regmap, GPIO consumer API, MFD.
- Uses `i2c_get_match_data()` to map DT compatible to device type.
- `shutdown` callback asserts reset GPIO high if present.

Risks:
- Optional reset GPIO errors other than `-EPROBE_DEFER` are ignored after storing `ret`; probe continues without hard failure.
- Reset timing includes a guessed assertion interval noted as undocumented.
- Child cell names are fixed to `*-q1-*` even though multiple compatibles map here.

Study notes:
- The reset pulse is an important integration detail; this core is doing hardware recovery, not just enumeration.
- `devm_mfd_add_devices()` makes lifecycle simpler than the older `mfd_add_devices()` pattern.

## `sources/bpf-next/drivers/mfd/lp8788-irq.c`
Purpose: IRQ domain and nested interrupt handling for the TI LP8788 MFD.

Important symbols/configuration:
- `struct lp8788_irq_data` tracks the parent `lp8788`, mutex, irq domain, and per-hwirq enable bitmap.
- `_irq_to_addr`, `_irq_to_enable_addr`, `_irq_to_mask`, `_irq_to_val` translate logical interrupt IDs into LP8788 status/mask register layout.
- `lp8788_irq_chip` implements enable/disable and bus lock/sync unlock hooks by writing LP8788 interrupt-enable registers.
- `lp8788_irq_handler()` bulk-reads 3 interrupt status bytes from `LP8788_INT_1` and forwards asserted bits via `handle_nested_irq()`.

Dependencies/integration:
- Depends on shared helpers from `lp8788.c` such as `lp8788_read_multi_bytes()` and `lp8788_update_bits()`.
- `lp8788_irq_init()` creates a linear IRQ domain tied to `dev_fwnode(lp->dev)` and requests a threaded parent IRQ.
- `lp8788_irq_exit()` frees the IRQ and removes the domain.

Risks:
- Handler comment says “reporting only if the irq is enabled”, but the code checks only status bits, not `irqd->enabled[]`; it assumes masked interrupts never appear in status delivery.
- `lp8788_irq_bus_sync_unlock()` ignores the return value from `lp8788_update_bits()`.
- `free_irq(lp->irq, lp->irqdm)` uses `lp->irqdm` as dev_id, while request used `irqd`; that mismatch is suspicious and could break teardown.

Study notes:
- This file is the core interrupt fanout layer for LP8788 child devices.
- The IRQ-domain mapping makes MFD child IRQ resources meaningful without direct hardware IRQ lines per function.

## `sources/bpf-next/drivers/mfd/lp8788.c`
Purpose: Core MFD driver for TI LP8788 PMIC, exporting shared register helpers and instantiating many functional child devices.

Important symbols/configuration:
- `lp8788_devs[]` enumerates a large child set: 4 buck regulators, 12 DLDOs, 10 ALDOs, ADC, charger, RTC, backlight, vibrator, key LED.
- `chg_irqs[]` and `rtc_irqs[]` define IRQ resource ranges for charger and RTC children.
- Exported helpers: `lp8788_read_byte`, `lp8788_read_multi_bytes`, `lp8788_write_byte`, `lp8788_update_bits`.
- `lp8788_platform_init()` runs optional platform-data `init_func`.

Dependencies/integration:
- Depends on I2C, regmap, MFD, and the IRQ support in `lp8788-irq.c`.
- Probe order: allocate state, init regmap, run platform init, initialize IRQ domain/parent IRQ, then `mfd_add_devices()`.
- Uses `subsys_initcall()` and explicit `i2c_add_driver()` rather than `module_i2c_driver()`.

Risks:
- No OF match table; discovery is I2C-ID/platform based here.
- Any failure after IRQ init jumps to `lp8788_irq_exit()`, so cleanup correctness depends on the IRQ file.
- Large fixed child inventory means integration assumptions live in headers/macros not shown here.

Study notes:
- This is a classic PMIC MFD root: it owns register transport and interrupt fanout, while functionality is delegated to many child drivers.
- Resource ranges for charger/RTC tie directly into the nested IRQ domain from the companion IRQ file.

## `sources/bpf-next/drivers/mfd/lpc_ich.c`
Purpose: Intel LPC/ICH bridge MFD driver that exposes watchdog, GPIO/pinctrl, and SPI flash controller subdevices across many Intel chipsets.

Important symbols/configuration:
- Large chipset taxonomy in `enum lpc_chipsets`, `lpc_chipset_info[]`, and `lpc_ich_ids[]`; these tables drive almost all runtime behavior.
- Resource templates: `wdt_ich_res`, `gpio_ich_res`, `intel_spi_res`, plus Apollo Lake/Denverton GPIO resource layouts.
- `struct lpc_ich_priv` caches PCI config register offsets and saved enable bits for restore.
- Key init paths: `lpc_ich_init_wdt`, `lpc_ich_init_gpio`, `lpc_ich_init_pinctrl`, `lpc_ich_init_spi`.
- Config-space enable helpers temporarily turn on ACPI/GPIO/PMC decode and restore them on remove or failure.

Dependencies/integration:
- Depends on PCI, ACPI, MFD, P2SB helpers, pinctrl presence checks, Intel SPI boardinfo, watchdog platform data.
- Child names include `iTCO_wdt`, `gpio_ich`, `intel-spi`, `apollolake-pinctrl`, `denverton-pinctrl`.
- Some children receive platform data or software nodes assembled here.

Risks:
- Uses global mutable `struct mfd_cell` and `struct resource` templates; probe-time mutation is simple but can be awkward if multiple instances exist concurrently.
- Resource-conflict handling is deliberately permissive; it may partially instantiate functionality and warn rather than fail.
- Writes PCI config bits to enable decode windows, so cleanup/restoration correctness matters.
- SPI write-enable callbacks depend on chipset-specific register semantics and hidden P2SB behavior.

Study notes:
- This file is mostly data-driven chipset plumbing.
- The main architectural pattern is “discover chipset variant from PCI ID, synthesize resources, then surface legacy southbridge blocks as platform children”.

## `sources/bpf-next/drivers/mfd/lpc_sch.c`
Purpose: MFD driver for Intel Poulsbo SCH / Tunnel Creek / Centerton / Quark LPC bridge, exposing SMBus, GPIO, and watchdog regions.

Important symbols/configuration:
- `sch_chipset_info[]` defines which I/O windows exist and their sizes per chipset.
- `lpc_sch_get_io()` reads decode registers and converts enabled PCI config values into `struct resource`.
- `lpc_sch_populate_cell()` allocates a one-resource `mfd_cell` dynamically for each function.
- Probe builds up to three cells: `isch_smbus`, `sch_gpio`, `ie6xx_wdt`.

Dependencies/integration:
- Depends on PCI and MFD.
- Uses `ignore_resource_conflicts = true` for cells.
- Device IDs directly map to chipset behavior via `lpc_sch_ids[]`.

Risks:
- Disabled decode registers are only warned about; absent blocks are skipped.
- No explicit child IRQ setup here, only I/O resource propagation.
- Uses stack-allocated `lpc_sch_cells[3]` passed immediately to `mfd_add_devices()`, which is fine because the core copies what it needs, but worth remembering when reading lifecycle.

Study notes:
- Simpler cousin of `lpc_ich.c`: pure I/O window discovery with little chipset-specific branching.
- Good example of dynamically constructing MFD cells rather than static tables.

## `sources/bpf-next/drivers/mfd/ls2k-bmc-core.c`
Purpose: Loongson-2K BMC core driver that surfaces framebuffer and multiple IPMI regions, and implements PCIe/BMC reset recovery logic.

Important symbols/configuration:
- Resource layout carves BAR0 into one display region and five IPMI blocks.
- `ls2k_bmc_cells[]` creates `simple-framebuffer` plus five `ls2k-ipmi-si` children.
- `ls2k_bmc_save_pci_data()` and `ls2k_bmc_recover_pci_data()` snapshot and restore both BMC and parent bridge PCI config state.
- `ls2k_bmc_interrupt()` rate-limits reset handling using `last_jiffies`; work runs in `ls2k_bmc_events_fn()` and uses `stop_machine()` during recovery.
- `ls2k_bmc_parse_mode()` parses a framebuffer mode string from mapped BAR memory.

Dependencies/integration:
- Depends on PCI, MFD, framebuffer platform data, aperture helpers, ACPI GSI registration, raw MMIO to Loongson GPIO registers, VT console helpers.
- Recovery logic touches parent PCIe bridge extended capabilities and LS7A-specific registers.
- Child add uses BAR0 as the parent resource window via `pci_resource_n(dev, 0)`.

Risks:
- Heavy-handed recovery path: `stop_machine()` freezes all CPUs, so correctness and latency matter.
- GPIO IRQ acquisition uses `acpi_register_gsi()` because the GPIO driver lacks `to_irq`; this is platform-specific glue.
- Several delays and retry counts are empirical or board-specific.
- `ls2k_bmc_parse_mode()` assumes a specific memory-encoded bootloader string format.

Study notes:
- This is more than an MFD enumerator; it owns a platform recovery mechanism for a disappearing PCIe endpoint.
- The framebuffer child is fed entirely from BAR memory rather than EDID/I2C discovery.

## `sources/bpf-next/drivers/mfd/macsmc.c`
Purpose: Apple SMC MFD driver built on Apple RTKit, providing shared key-value access, notification handling, and child devices for input/power/gpio/hwmon/reboot/rtc.

Important symbols/configuration:
- Message protocol fields are packed into 64-bit RTKit messages via `SMC_MSG`, `SMC_SIZE`, `SMC_WSIZE`, `SMC_ID`, `SMC_DATA`.
- `apple_smc_cmd_locked()` is the synchronous command engine with completion wait and message ID validation.
- `apple_smc_rw_locked()` handles read/write/RW key operations, using shared SRAM for payloads larger than 4 bytes.
- Exported APIs: `apple_smc_read`, `apple_smc_write`, `apple_smc_rw`, `apple_smc_get_key_by_index`, `apple_smc_get_key_info`, `apple_smc_enter_atomic`, `apple_smc_write_atomic`.
- RTKit callbacks manage shared-memory setup, boot completion, command replies, crash notification, and async event dispatch.

Dependencies/integration:
- Depends on RTKit, notifier chains, platform resources, MFD.
- Probe maps SRAM resource index 1, boots RTKit, initializes the SMC endpoint, reads key count via `SMC_KEY(#KEY)`, enables notifications, then registers children.
- Child list mixes unconditional and OF-filtered cells.

Risks:
- Correctness depends on mailbox protocol sequencing and shared SRAM bounds checking.
- Atomic-mode writes poll RTKit manually with spinlock protection; misuse outside shutdown/reboot paths would be fragile.
- The file references helper macros/functions like `apple_smc_read_u32` and `apple_smc_write_flag` defined elsewhere.
- `SMC_KEY(#KEY)` is unusual syntax and depends on macro behavior in headers not shown.

Study notes:
- This file is both transport layer and API surface for Apple SMC consumers.
- Notification delivery is intentionally split: early receive path handles replies/boot, worker-thread path handles async notifications.

## `sources/bpf-next/drivers/mfd/madera-core.c`
Purpose: Core MFD/power-management layer for Cirrus Logic Madera audio codecs, covering bring-up, reset handling, patching, runtime PM, regulator/clock sequencing, and child device registration.

Important symbols/configuration:
- Device-specific child tables (`cs47l15_devs`, `cs47l35_devs`, `cs47l85_devs`, `cs47l90_devs`, `cs47l92_devs`) encode subdevice inventory and required parent supplies.
- `madera_name_from_type()` maps enum type to user-facing name and is exported.
- Boot/reset helpers: `madera_wait_for_boot_noack`, `madera_wait_for_boot`, `madera_soft_reset`, `madera_enable_hard_reset`, `madera_disable_hard_reset`.
- Runtime PM ops handle DCVDD, reset behavior, boot polling, and regcache sync.
- `madera_dev_init()` is the major bring-up routine: clocks, reset GPIO, regulators, hard/soft reset, silicon ID verification, patch selection, 32k clock enable, runtime PM, child add.
- `madera_dev_exit()` tears down children, PM, regulators, clocks, and reset state.

Dependencies/integration:
- Depends on regmap, regulators, clocks, GPIO reset line, runtime PM, MFD, and patch/regmap definitions declared in `madera.h` and other files not shown.
- Some variants need an `madera-ldo1` child before `DCVDD` lookup.
- OF match table is exported for bus frontends.

Risks:
- Complex sequencing; failure paths must balance hard reset, multiple regulators, regcache mode, runtime PM, and child shutdown order.
- Uses non-devm regulator get/put and non-devm `mfd_add_devices()` intentionally for teardown ordering.
- Variant support is compile-time gated with `IS_ENABLED(CONFIG_MFD_CS47Lxx)` and runtime silicon ID matching.
- Behavior differs when reset GPIO is missing or `reset_errata` applies.

Study notes:
- This is the actual Madera “brains”; I2C/SPI frontends only provide transport.
- Pay attention to the distinction between 16-bit and 32-bit regmaps and to why BOOT_DONE must be acknowledged.

## `sources/bpf-next/drivers/mfd/madera-i2c.c`
Purpose: I2C transport frontend for Madera codecs; selects variant-specific regmap configs and delegates everything else to `madera_dev_init()`.

Important symbols/configuration:
- Probe maps match data `enum madera_type` to `cs47lxx_*_i2c_regmap` pairs.
- `madera->regmap` and `madera->regmap_32bit` are both initialized over I2C.
- Stores `type`, `type_name`, `dev`, and `irq`, then calls `madera_dev_init()`.

Dependencies/integration:
- Depends on `madera.h` declarations and variant regmap configs/patches defined elsewhere.
- Uses `madera_pm_ops` and `madera_of_match` from the core file.
- Remove calls `madera_dev_exit()`.

Risks:
- Probe fails if kernel is built without support for the matched codec, even if the top-level MFD frontend is present.
- No extra cleanup here beyond `madera_dev_exit()`; correctness is centralized in the core.

Study notes:
- This file is thin by design.
- Compare it with `madera-spi.c`; the only meaningful difference is the regmap transport initializer.

## `sources/bpf-next/drivers/mfd/madera-spi.c`
Purpose: SPI transport frontend for Madera codecs; mirrors the I2C frontend with SPI-specific regmap initialization.

Important symbols/configuration:
- Uses `spi_get_device_match_data()` to obtain `enum madera_type`.
- Selects variant-specific `*_spi_regmap` configs for both 16-bit and 32-bit maps.
- Populates `madera` state and calls `madera_dev_init()`.

Dependencies/integration:
- Depends on the same core abstractions as the I2C file: `madera_pm_ops`, `madera_of_match`, bus-independent init/exit.
- Remove uses `spi_get_drvdata()` and calls `madera_dev_exit()`.

Risks:
- Same compile-time support gating as the I2C frontend.
- Driver name is still `"madera"`, so bus type is the main differentiation.

Study notes:
- Reading this together with `madera-i2c.c` shows the bus/core split cleanly.
- All substantive power/reset/child logic lives in `madera-core.c`.

## `sources/bpf-next/drivers/mfd/madera.h`
Purpose: Internal header for Madera MFD code, declaring shared core entry points, PM/OF metadata, variant regmap configs, and patch hooks.

Important symbols/configuration:
- Declares `madera_dev_init`, `madera_dev_exit`, `madera_name_from_type`.
- Exposes `madera_pm_ops` and `madera_of_match` for bus frontends.
- Declares per-variant 16-bit and 32-bit regmap configs for SPI and I2C, plus patch functions.

Dependencies/integration:
- Includes `<linux/of.h>` and `<linux/pm.h>`.
- Assumes `struct madera` and `enum madera_type` come from external headers included by C files.

Risks:
- This header is a central contract between the core and bus frontends; any mismatch in declared regmap configs or patch functions breaks build/link.
- No include for regmap types here, so indirect inclusion from users must provide them.

Study notes:
- Useful map of what variant-specific objects the rest of the MFD implementation expects to exist.

## `sources/bpf-next/drivers/mfd/max14577.c`
Purpose: Core MFD and IRQ setup for MAX14577 / MAX77836 companion PMICs, plus shared charger current calculations used by children.

Important symbols/configuration:
- `maxim_charger_currents[]` and `maxim_charger_calc_reg_current()` are exported shared charger-current helpers.
- Separate child sets for MAX14577 and MAX77836; MAX77836 adds a battery child.
- Separate regmap IRQ chips for MUIC and PMIC interrupt blocks; MAX77836 has an extra PMIC I2C client/regmap/IRQ domain.
- `max14577_i2c_probe()` handles DT/platform data, regmap init, IRQ chip add, MAX77836-specific extra initialization, and child registration.
- Suspend/resume disable the IRQ around system sleep to avoid I2C access before controller resume.

Dependencies/integration:
- Depends on I2C, regmap, regmap-irq, MFD, and headers for register/mask definitions.
- OF match data selects device type.
- `max77836_init()` creates an extra dummy I2C device at `I2C_ADDR_PMIC`.

Risks:
- Probe hard-requires platform data, even for DT, though DT path allocates a blank pdata struct locally.
- Multiple IRQ chips share the same physical IRQ for MAX77836; masking/unmasking discipline matters.
- `maxim_charger_calc_reg_current()` intentionally may return a value below `min_ua`, which users must understand.

Study notes:
- This is both an MFD root and a small shared math library.
- The MAX77836 split-I2C topology is the most important structural detail.

## `sources/bpf-next/drivers/mfd/max7360.c`
Purpose: Core MFD driver for MAX7360 IO expander, responsible for reset, initial masking of interrupts, regmap setup, and subdevice enumeration.

Important symbols/configuration:
- `max7360_cells[]` exposes pinctrl, PWM, keypad, rotary, GPO, and GPIO children.
- `max7360_regmap_config` uses a Maple cache and marks key FIFO / timeout / rotary count ranges volatile.
- `max7360_reset()` restores GPIO/autosleep/debounce defaults and drops the relevant regcache region.
- `max7360_mask_irqs()` proactively masks GPIO/PWM interrupt sources on all ports and ACKs pending GPIO input status.

Dependencies/integration:
- Depends on I2C, regmap, MFD.
- Uses device-tree compatibles only for GPO/GPIO children.
- `devm_mfd_add_devices()` handles lifecycle.

Risks:
- Reset sequence is opinionated and rewrites device state unconditionally on probe.
- IRQ masking rationale depends on shared interrupt-line behavior with the rotary encoder child.
- No parent IRQ handling is established here; children must operate with whatever line handling is external or absent.

Study notes:
- Good example of an MFD core doing early sanitization to keep optional children from disturbing each other.
- The explicit cache drop after reset is important because the driver invalidates previously assumed register state.

## `sources/bpf-next/drivers/mfd/max77541.c`
Purpose: Core driver for MAX77540/MAX77541 PMICs, setting up shared regmap, multiple regmap IRQ chips, wakeup, and regulator/ADC children.

Important symbols/configuration:
- Four IRQ-chip descriptions: source, topsys, buck, and ADC.
- `max77540_devs[]` exposes only regulator; `max77541_devs[]` adds ADC.
- `max77541_pmic_irq_init()` attaches all relevant IRQ chips to the same physical IRQ with `IRQF_ONESHOT | IRQF_SHARED`.
- `max77541_pmic_setup()` chooses cells by device ID and adds wakeup support.

Dependencies/integration:
- Depends on I2C, regmap, regmap-irq, MFD, firmware property matching.
- Device type comes from I2C/OF match data and is stored in `max77541->id`.

Risks:
- No readable/writable access restrictions in regmap config; correctness relies on callers using valid register definitions.
- Multiple regmap IRQ chips on one regmap/IRQ are fine, but debugging interrupt routing may be nontrivial.
- No explicit top-level silicon ID readback.

Study notes:
- The split IRQ chips reflect functional interrupt grouping more than transport separation.
- `MAX77540` vs `MAX77541` differentiation is mainly child inventory.

## `sources/bpf-next/drivers/mfd/max77620.c`
Purpose: MFD core for MAX77620/MAX20024/MAX77663 PMICs, handling regmap, IRQ hierarchy, flexible power sequencer (FPS) programming, power-off registration, suspend/resume FPS behavior, and child enumeration.

Important symbols/configuration:
- Child sets differ per chip family; common blocks include pinctrl/clock/watchdog/gpio/rtc/power, with PMIC child names varying.
- Regmap configs differ in readable range and max register per chip.
- `max77620_top_irq_chip` masks `GLBLM` before servicing and unmasks after servicing to serialize top-level interrupt handling.
- FPS handling: `max77620_get_fps_period_reg_value`, `max77620_config_fps`, `max77620_initialise_fps`.
- `max77620_pm_power_off()` uses a global `max77620_scratch` and writes soft-reset/power-off bit.

Dependencies/integration:
- Depends on I2C, regmap, regmap-irq, MFD, DT child nodes under `"fps"`.
- Uses `regmap_irq_get_domain()` when adding MFD children so subdevices can consume nested IRQs.
- Built in with `builtin_i2c_driver()`.

Risks:
- Global `pm_power_off` registration is singleton and process-wide.
- FPS configuration is highly DT-driven and silently leaves defaults when properties are absent.
- Suspend/resume mutates FPS periods and sleep/wake bits, so mismatched expectations in child drivers or firmware could matter.
- `max77620_scratch` and `pm_power_off` are legacy global hooks.

Study notes:
- The FPS logic is the distinguishing feature of this driver compared with simpler PMIC MFD roots.
- Interrupt handling is notable for explicit hardware global-mask choreography.

## `sources/bpf-next/drivers/mfd/max77650.c`
Purpose: Core MFD for MAX77650/77651, with chip-ID validation, low-power mode disablement, IRQ-domain setup, and child registration for regulator/charger/gpio/led/onkey.

Important symbols/configuration:
- `max77650_irqs[]` describes two-register interrupt layout, including edge-both typing for GPI.
- `max77650_irq_chip` uses `type_in_mask`, `init_ack_masked`, and `clear_on_unmask`.
- Child resources pass named IRQs to charger/gpio/onkey subdrivers.
- Probe reads `MAX77650_REG_CID`, validates supported variants, disables low-power mode via `MAX77650_REG_CNFG_GLBL`, adds IRQ chip, then children.

Dependencies/integration:
- Depends on I2C, regmap, regmap-irq, MFD, OF.
- Nested IRQ domain from regmap-irq is passed to children.

Risks:
- Always forces normal-power mode regardless of board policy.
- Only `"maxim,max77650"` OF compatible is listed even though several CID variants are accepted.
- No suspend/resume logic here; wake behavior is delegated to children or IRQ core defaults.

Study notes:
- This is a tight, modern regmap-irq-based MFD root.
- The typed GPI interrupt entry is the main unusual IRQ detail.

## `sources/bpf-next/drivers/mfd/max77686.c`
Purpose: Core MFD for MAX77686/MAX77802, configuring shared regmap/IRQ handling and exposing PMIC/RTC/clock children.

Important symbols/configuration:
- Separate child tables for MAX77686 and MAX77802.
- MAX77802 has richer regmap policy functions: readable/writeable/precious/volatile filtering and Maple caching.
- `max77686_irqs[]` define the common PMIC interrupt set; MAX77802 reuses the same masks in a separate IRQ-chip descriptor.
- Probe selects regmap config, IRQ chip, and cell set by OF match data, reads `DEVICE_ID`, adds regmap IRQ chip, and registers children.
- Suspend/resume disables the shared IRQ around system sleep.

Dependencies/integration:
- Depends on I2C, regmap, regmap-irq, MFD, OF.
- Unlike many older drivers, child addition is devm-managed.

Risks:
- Device type comes only from OF match data; there is no I2C ID table fallback in this file.
- Reading `MAX77686_REG_DEVICE_ID` is used more as presence check than variant discrimination.
- For MAX77802, regmap accessibility policy spans both PMIC and RTC address spaces in one map, which is subtle.

Study notes:
- Interesting because MAX77802 folds PMIC and RTC register policies into a single filtered regmap.
- Otherwise structurally conventional.

## `sources/bpf-next/drivers/mfd/max77693.c`
Purpose: Core MFD for MAX77693, coordinating several I2C subfunctions (PMIC, MUIC, haptic), multiple IRQ chips, and child device registration.

Important symbols/configuration:
- Creates dummy I2C clients for MUIC and haptic blocks at fixed addresses.
- Separate regmaps for PMIC, MUIC, and haptic; PMIC regmap also carries LED, topsys, and charger IRQ chips.
- `max77693_devs[]` exposes pmic, charger, muic, haptic, and led children.
- Probe sequence: PMIC regmap, ID read, create MUIC/haptic clients, init their regmaps, add four IRQ chips, unmask `INTSRC`, enable runtime-active state, then add children.
- Suspend/resume toggles IRQ wake/enable around sleep.

Dependencies/integration:
- Depends on I2C, regmap, regmap-irq, MFD, runtime PM.
- All functional interrupt groups share the same physical IRQ.

Risks:
- Large probe surface with many failure labels; cleanup correctness is important.
- MUIC regmap must exist before child probe because IRQ setup uses it preemptively.
- Dummy I2C client topology is essential; address conflicts or bus quirks would affect bring-up.

Study notes:
- This is a good example of a multi-address compound device model.
- The interrupt source unmask at the end of probe is a key integration step.

## `sources/bpf-next/drivers/mfd/max77705.c`
Purpose: Core MFD for MAX77705 PMIC, with restricted regmap access tables, revision gating, top-level IRQ chip, and child registration for RGB, charger, and haptic.

Important symbols/configuration:
- Explicit readable/writable access tables constrain regmap usage.
- Probe checks `MAX77705_PMIC_REG_PMICREV` and only accepts `MAX77705_PASS3`.
- Sets “Active Discharge Enable” by updating `MAX77705_PMIC_REG_MAINCTRL1`.
- `max77705_irq_chip` surfaces four top-level sources: charger, top, fuel gauge, USB-C.
- Children are OF-described via `MFD_CELL_OF`.

Dependencies/integration:
- Depends on I2C, regmap, regmap-irq, MFD, OF.
- Reuses `struct max77693_dev` from shared Maxim infrastructure headers.

Risks:
- Hard refusal of all revisions except PASS3 makes the driver intentionally narrow.
- Top-level IRQ chip exists, but this file only exposes children for some blocks; fuel-gauge/USB-C interrupt consumers are not visible here.
- No explicit error check on `regmap_update_bits()` for active discharge enable.

Study notes:
- Compared with older Maxim MFDs, this one is more conservative in accepted silicon and register exposure.
- The access tables are worth studying because they document the intended register surface.

## `sources/bpf-next/drivers/mfd/max77714.c`
Purpose: Core MFD for MAX77714, responsible for regmap access control, external oscillator bring-up, IRQ chip setup, and watchdog/RTC child registration.

Important symbols/configuration:
- Access tables define a small register surface around interrupt, 32k, and global config registers.
- `max77714_setup_xosc()` sets `XOSC_RETRY`, reads oscillator status/load capacitance, and logs whether internal or external oscillator is active.
- `max77714_irq_chip` exposes six top-level IRQ lines.
- `max77714_cells[]` contains only watchdog and RTC children.

Dependencies/integration:
- Depends on I2C, regmap, regmap-irq, MFD, OF.
- Probe does not pass IRQ domain to children explicitly; they likely use shared lookup by name/parent.

Risks:
- Oscillator setup is applied unconditionally at probe.
- Child set is minimal despite more top-level IRQ categories existing, so not all hardware blocks are represented here.
- Logging of oscillator source depends on bit interpretation from status register; load-cap mapping is local knowledge.

Study notes:
- Small, focused PMIC MFD core.
- The oscillator configuration step is its main hardware-specific behavior.

## `sources/bpf-next/drivers/mfd/max77759.c`
Purpose: Complex core MFD for MAX77759 USB Type-C companion PMIC, managing three register blocks (`top`, `maxq`, `charger`), layered IRQ domains, and a synchronous MaxQ command channel.

Important symbols/configuration:
- Three regmap configs with explicit access tables: `top`, `maxq`, `charger`.
- Three IRQ layers: PMIC `INTSRC`, chained MAXQ interrupts, chained TOPSYS interrupts, chained charger interrupts.
- `struct max77759_i2c_subdev` describes extra I2C/regmap blocks; charger uses address `0x69`, MaxQ shares the main address.
- `max77759_maxq_command()` is exported; it writes AP_DATAOUT registers, waits on `cmd_done`, reads AP_DATAIN, and verifies echoed opcode.
- Child sets are split by block: top-level NVMEM, MaxQ GPIO, charger.

Dependencies/integration:
- Depends on I2C, regmap, regmap-irq, MFD, mutex/completion synchronization.
- Uses `regmap_attach_dev()` so sub-regmaps are attached to the parent device.
- `apcmdres_irq_handler()` completes MaxQ command waits when the dedicated nested IRQ fires.

Risks:
- Command/response protocol correctness depends on interrupt delivery and register semantics across the MaxQ block.
- Chained IRQ setup is multi-stage and sensitive to regmap-irq domain creation.
- The driver assumes PMIC ID `59` exactly.
- Access tables are strict; unexpected register accesses will fail rather than silently work.

Study notes:
- This is the most layered IRQ design in the set.
- The MaxQ command helper is the notable exported interface; everything else is MFD plumbing around it.

## `sources/bpf-next/drivers/mfd/max77843.c`
Purpose: Core MFD for MAX77843, exposing MUIC, regulator, charger, fuel-gauge, and haptic children with topsys IRQ handling and a charger sub-I2C/regmap.

Important symbols/configuration:
- `max77843_devs[]` lists five child devices.
- Main regmap covers system/top registers; separate dummy I2C client at `I2C_ADDR_CHG` provides charger regmap.
- `max77843_irq_chip` exposes four TOPSYS interrupts from `SYSINTSRC/SYSINTMASK`.
- Probe reads PMIC ID, initializes charger subclient/regmap, unmasks interrupt sources, registers children, and enables wakeup.
- Driver uses `subsys_initcall()` rather than the macro wrapper.

Dependencies/integration:
- Depends on I2C, regmap, regmap-irq, MFD, shared Maxim common/private headers.
- Only topsys IRQ chip is created here; child drivers likely access charger/fuel subsystems directly through regmaps or separate mechanisms not shown.

Risks:
- No remove function is shown in the excerpt; lifecycle relies on module/subsys init path and devm for some pieces, but not for `regmap_add_irq_chip()`.
- Error path after `max77843_chg_init()` does not explicitly unregister charger dummy client here.
- Interrupt-source unmask uses bitwise negation of mask bits cast to unsigned int; conventional but easy to misread.

Study notes:
- Structurally similar to other Samsung-era Maxim compound-device drivers.
- Charger block uses separate I2C addressing even though only one top-level IRQ chip is visible here.

## `sources/bpf-next/drivers/mfd/max8907.c`
Purpose: Core MFD for MAX8907, with separate general and RTC I2C/regmap blocks, three IRQ chips, optional system power-off hook, and regulator/RTC child registration.

Important symbols/configuration:
- `max8907_regmap_gen_config` and `max8907_regmap_rtc_config` define separate cache/volatile/precious/writeable policies.
- IRQ chips: charger, on/off, and RTC, each bound to the shared physical IRQ.
- Probe may set global `pm_power_off` via `max8907_power_off()` if platform data or DT marks it as a system power controller.
- Creates RTC dummy I2C client at `MAX8907_RTC_I2C_ADDR`, then adds IRQ chips and child devices.

Dependencies/integration:
- Depends on I2C, regmap, regmap-irq, MFD, OF.
- Child inventory is small: `max8907-regulator` and `max8907-rtc`.

Risks:
- Uses global singleton `max8907_pm_off` with legacy `pm_power_off`.
- Multiple regmap IRQ chips share the same IRQ and mix two regmaps.
- Writeability is defined as the inverse of volatility for general regs, which is compact but couples two policies tightly.
- Error handling is older style with many manual unwind labels.

Study notes:
- This is an older MFD design pattern but still a useful example of split-address PMIC/RTC support.
- Precious/volatile register policies are important because many IRQ/status registers are destructive to read.
