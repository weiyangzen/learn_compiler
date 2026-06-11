## `sources/bpf-next/drivers/input/touchscreen/colibri-vf50-ts.c`
- Purpose: platform driver for the Toradex Colibri VF50 4-wire resistive touchscreen using GPIO plate driving plus 4 IIO ADC channels.
- Important symbols: `struct vf50_touch_device`; `adc_ts_measure()` averages `COLI_TOUCH_NO_OF_AVGS`; `vf50_ts_irq_bh()` does the main sampling loop and derives pseudo-pressure from `z1/z2`; `vf50_ts_enable_touch_detection()` flips pinctrl to idle state for pull-up based pen detection.
- Configuration/dependencies: requires exactly 4 ADC channels from `iio_channel_get_all()`, GPIOs `xp/xm/yp/ym`, an IRQ, and DT property `vf50-ts-min-pressure`; depends on GPIO, IIO, pinctrl PM state switching, and input core.
- Integration role: `probe()` wires resources, registers an input device with `ABS_X/ABS_Y/ABS_PRESSURE`, and uses a threaded IRQ only; `open()` enables detection, `close()` stops the sampling loop and synchronizes IRQ completion.
- Risks/study notes: pressure range is ad hoc (`2000 - val_p`) while input capability advertises pressure max `VF_ADC_MAX`; first sample is always discarded to mask startup instability; repeated pinctrl/GPIO mode changes are timing-sensitive and failures from `pinctrl_pm_select_*()` are ignored.

## `sources/bpf-next/drivers/input/touchscreen/cy8ctma140.c`
- Purpose: I2C multitouch driver for Cypress CY8CTMA140/TMA140, handling up to 4 tracked fingers from fixed-format packets.
- Important symbols: `cy8ctma140_report()` decodes contacts at hard-coded offsets and uses firmware-supplied contact IDs for MT slots; `cy8ctma140_irq_thread()` performs a 2-message transfer from command `CY8CTMA140_GET_FINGERS`; `cy8ctma140_init()` queries basic FW info.
- Configuration/dependencies: depends on I2C, `touchscreen_parse_properties()`, MT slot support, and two regulators named `vcpin` and `vdd`; compatible string is `"cypress,cy8ctma140"`.
- Integration role: `probe()` powers the controller, installs a devm power-off action, requests threaded IRQ, initializes firmware, then registers an MT input device.
- Risks/study notes: `prev_fingers/prev_f1id/prev_f2id` are currently unused; packet layout is hard-coded rather than descriptor-driven; button/touchkey bytes are explicitly unhandled even though comments note some hardware uses them.

## `sources/bpf-next/drivers/input/touchscreen/cy8ctmg110_ts.c`
- Purpose: simple I2C single-touch driver for Cypress CY8CTMG110, reading one coordinate pair and touch state from register windows.
- Important symbols: `cy8ctmg110_read_regs()`/`write_regs()` implement register IO; `cy8ctmg110_touch_pos()` reads from `CY8CTMG110_TOUCH_X1`; `cy8ctmg110_set_sleepmode()` programs wake/sleep timing registers.
- Configuration/dependencies: needs I2C, optional reset GPIO, and IRQ; coordinates are fixed to `759x465`; PM callbacks gate sleep mode and reset.
- Integration role: `probe()` allocates input device, powers through reset deassertion, exits sleep mode, installs shutdown action, and registers threaded IRQ and input device.
- Risks/study notes: `i2c_check_functionality()` asks for SMBus word support, but actual transfers use raw `i2c_transfer()`/`i2c_master_send()`; only first touch is reported although controller register map exposes second contact and gesture fields.

## `sources/bpf-next/drivers/input/touchscreen/cyttsp5.c`
- Purpose: full HID-over-I2C touchscreen driver for Cypress/Parade TrueTouch Gen5 devices, including bootloader exit, HID descriptor fetch, sysinfo query, multitouch, buttons, and suspend/resume power commands.
- Important symbols: `struct cyttsp5` holds command/response buffers and parsed sysinfo; `cyttsp5_read()`/`write()` wrap HID framing over regmap; `cyttsp5_startup()` sequences bootloader launch, HID descriptor fetch, touch report setup, and sysinfo load; `cyttsp5_handle_irq()` demuxes touch/button/response reports.
- Configuration/dependencies: depends on regmap, CRC-ITU-T, regulators `vdd`/`vddio`, optional reset GPIO, DT keycodes via `"linux,keycodes"`, and touchscreen property parsing; compatible `"cypress,tt21000"`.
- Integration role: common I2C probe creates regmap, then `cyttsp5_probe()` powers hardware, resets it, installs IRQ, initializes protocol state, sets up key bits, and registers an MT input device.
- Risks/study notes: touch report parsing is descriptor-independent and assumes fixed field offsets/sizes; command completion relies on IRQ-delivered responses, so interrupt loss can stall init/power transitions; button reporting calls `input_sync()` per button, which is functional but chatty.

## `sources/bpf-next/drivers/input/touchscreen/cyttsp_core.c`
- Purpose: core transport-independent driver for older Cypress TTSP Gen3 parts, shared by I2C and SPI frontends.
- Important symbols: retrying bus helpers `ttsp_read_block_data()`/`write_block_data()`, bootloader control (`cyttsp_load_bl_regs()`, `cyttsp_exit_bl_mode()`), mode changes (`cyttsp_set_sysinfo_mode()`, `cyttsp_set_operational_mode()`), IRQ handler `cyttsp_irq()`, and exported `cyttsp_probe()`.
- Configuration/dependencies: uses bus callbacks from `struct cyttsp_bus_ops`, regulators `vcpin`/`vdd`, optional reset GPIO, DT/device properties `bootloader-key`, `use-handshake`, `active-distance`, `active-interval-ms`, `lowpower-interval-ms`, `touch-timeout-ms`.
- Integration role: centralizes power-on, reset, bootloader exit, MT slot reporting, input open/close, and PM logic; transport files only provide bus read/write methods and call `cyttsp_probe()`.
- Risks/study notes: `bootloader-key` is treated as mandatory here; touch packet validation is shallow and large-area/bad-packet cases simply drop all tracks; `cyttsp_enable()` assumes a failed first read is acceptable only as wakeup side effect, which is hardware-protocol specific.

## `sources/bpf-next/drivers/input/touchscreen/cyttsp_core.h`
- Purpose: shared ABI/header for the TTSP Gen3 core plus bus frontends.
- Important symbols: wire-format structs `cyttsp_tch`, `cyttsp_xydata`, `cyttsp_sysinfo_data`, `cyttsp_bootloader_data`; transport interface `struct cyttsp_bus_ops`; runtime state `struct cyttsp`; exported `cyttsp_probe()` and `cyttsp_pm_ops`.
- Configuration/dependencies: defines `CY_NUM_RETRY`, state enum `CY_IDLE_STATE/CY_ACTIVE_STATE/CY_BL_STATE`, and embeds flexible `xfer_buf[]` for transport-specific scratch space.
- Integration role: establishes the contract between core logic and I2C/SPI wrappers, especially the register-level `read`/`write` callbacks and shared PM symbol.
- Risks/study notes: packed protocol structs encode endianness assumptions directly; header exposes many internal fields, so core/frontends are tightly coupled rather than opaque.

## `sources/bpf-next/drivers/input/touchscreen/cyttsp_i2c.c`
- Purpose: I2C transport wrapper for TTSP Gen3 core.
- Important symbols: `cyttsp_i2c_read_block_data()` and `cyttsp_i2c_write_block_data()` implement the addressing scheme where bit 8 of the register address is ORed into the slave address.
- Configuration/dependencies: depends on raw I2C support (`I2C_FUNC_I2C`), shared core header, and OF compatibles `"cypress,cy8ctma340"` / `"cypress,cy8ctst341"`.
- Integration role: `probe()` verifies bus capability, calls `cyttsp_probe()` with `CY_I2C_DATA_SIZE`, and stores returned core state in client data; PM is delegated to exported `cyttsp_pm_ops`.
- Risks/study notes: transport logic assumes the device uses the alternate-address bit convention; all device-specific behavior lives in core, so failures here are almost entirely bus framing related.

## `sources/bpf-next/drivers/input/touchscreen/cyttsp_spi.c`
- Purpose: SPI transport wrapper for TTSP Gen3 core.
- Important symbols: `cyttsp_spi_xfer()` builds Cypress full-duplex command frames, checks protocol ACK bytes `0x62/0x9D`, and supports read/write opcodes; wrapper bus ops feed the shared core.
- Configuration/dependencies: depends on SPI mode 0, 8-bit words, scratch buffer size `CY_SPI_DATA_BUF_SIZE`, and shared PM via `cyttsp_pm_ops`.
- Integration role: `probe()` configures the SPI device, then calls `cyttsp_probe()` with a larger transfer buffer because SPI uses shared TX/RX staging.
- Risks/study notes: ACK validation is the real success criterion even if `spi_sync()` reported an error; read path uses two transfers in one message and assumes command/data phasing exactly matches device expectations.

## `sources/bpf-next/drivers/input/touchscreen/da9034-ts.c`
- Purpose: platform touchscreen driver for the DA9034 PMIC’s built-in touchscreen interface.
- Important symbols: state machine in `da9034_event_handler()` with states `IDLE/BUSY/STOP/WAIT`; `read_tsi()` reconstructs 10-bit X/Y from PMIC registers; notifier callback reacts to PMIC pen-down and TSI-ready events.
- Configuration/dependencies: depends on DA903x MFD APIs (`da903x_read/write/set_bits/query_status/register_notifier`), platform data `struct da9034_touch_pdata`, delayed work, and input core.
- Integration role: input `open()` enables ADC LDO, programs controller timing, registers PMIC notifier, and enables pen detection; events are polled/continued through delayed work between samples.
- Risks/study notes: logic explicitly works around unreliable immediate pen up/down visibility by `mdelay(1)` and a synthetic recheck; platform data, not DT/properties, supplies inversion and interval tuning.

## `sources/bpf-next/drivers/input/touchscreen/da9052_tsi.c`
- Purpose: platform driver for DA9052 PMIC touchscreen interface with pen-down IRQ, TSI-ready IRQ, and delayed work to detect pen release.
- Important symbols: `da9052_ts_adc_toggle()` tracks ADC enable state; `da9052_ts_pendwn_irq()` switches IRQ masking from pen-down to ready; `da9052_ts_pen_work()` polls `TSI_LSB` for pen-up and repairs IRQ state.
- Configuration/dependencies: depends on DA9052 MFD register/IRQ helpers, delayed work, and raw input allocation; no DT parsing is visible here.
- Integration role: `probe()` configures GPIO/ADC/TSI registers, requests two PMIC IRQs, and registers an input device whose open/close paths only enable/disable pen detection and IRQs.
- Risks/study notes: close path manually rebalances nested `PENDOWN` IRQ disable/enable counts when ADC was active; release handling relies on polling plus a register write workaround for “quick pen down/up” IRQ loss.

## `sources/bpf-next/drivers/input/touchscreen/dynapro.c`
- Purpose: serio/RS232 driver for Dynapro 3-byte touchscreen packets.
- Important symbols: packet macros decode 10-bit X/Y and touch bit from `data[0..2]`; `dynapro_interrupt()` uses high bit on byte 0 for framing; `dynapro_process_data()` reports ABS and BTN_TOUCH after every full frame.
- Configuration/dependencies: depends on serio protocol `SERIO_DYNAPRO`; uses classic non-devm serio/input allocation and teardown.
- Integration role: `connect()` opens the serio port, registers an input device with fixed 10-bit ranges, and thereafter only the interrupt path feeds events.
- Risks/study notes: synchronization is minimal: any non-start byte at frame start just logs and waits; no checksum or escape handling exists, so serial noise can distort single packets.

## `sources/bpf-next/drivers/input/touchscreen/edt-ft5x06.c`
- Purpose: feature-rich I2C driver for EDT/FocalTech FT5x06-family controllers, including several firmware generations, sysfs tuning, optional factory/debugfs mode, suspend power control, and multitouch reporting.
- Important symbols: `struct edt_ft5x06_ts_data` stores firmware flavor, register map, cached tunables, and data format details; `edt_ft5x06_ts_identify()` distinguishes M06/M09/M12/EV_FT/GENERIC_FT and may replace regmap with custom M06 CRC-framed accessors; ISR `edt_ft5x06_ts_isr()` decodes point records with per-version layout differences.
- Configuration/dependencies: uses regulators `vcc`/`iovcc`, optional `reset`/`wake` GPIOs, OF/device properties for `threshold`, `gain`, `offset`, `offset-x`, `offset-y`, `report-rate-hz`, and debugfs when enabled; matched chip data sets `max_support_points`.
- Integration role: probe powers the chip with strict delays, identifies firmware family, selects register addresses/data packet format, programs defaults, registers an MT device, exposes sysfs attributes, and optionally debugfs raw/factory access.
- Risks/study notes: support matrix is heavily heuristic for “generic” firmwares; M06 factory/work-mode switching disables IRQs and allocates large raw buffers lazily; many regmap writes in restore/default paths ignore return codes, so partial reconfiguration is possible.

## `sources/bpf-next/drivers/input/touchscreen/eeti_ts.c`
- Purpose: small I2C driver for EETI panels using fixed 6-byte motion packets and optional attention GPIO.
- Important symbols: `eeti_ts_report_event()` decodes variable resolution from report bits and reports optional pressure; `eeti_ts_isr()` loops while `attn_gpio` indicates queued data; open/close only start and stop IRQ processing.
- Configuration/dependencies: depends on I2C, optional `attn` GPIO, touchscreen property parsing, and PM wake handling; compatible `"eeti,exc3000-i2c"` is exposed here even though protocol is distinct from `exc3000.c`.
- Integration role: probe does almost no hardware probing, registers a threaded IRQ, disables the device until the input node is opened, and uses suspend/resume to stop/start collection around wake capability.
- Risks/study notes: comments acknowledge the device is effectively unprobeable over I2C; without `attn_gpio`, driver assumes level-triggered IRQ reassertion for backlog draining.

## `sources/bpf-next/drivers/input/touchscreen/egalax_ts.c`
- Purpose: I2C multitouch driver for EETI eGalax controllers in report mode `0x04`.
- Important symbols: `egalax_ts_interrupt()` reads one 10-byte packet, rejects mouse/vendor modes, decodes slot id/valid/down bits, and reports MT position plus pressure; `egalax_wake_up_device()` toggles a `"wakeup"` GPIO to generate the falling edge the controller expects.
- Configuration/dependencies: depends on I2C, MT slots, optional wakeup GPIO, and PM commands; suspend sends a hard-coded vendor suspend packet unless wakeup is used.
- Integration role: probe wakes the controller, sends a firmware-version request (but does not parse a reply here), sets up MT-capable input ranges, and attaches a threaded IRQ.
- Risks/study notes: driver ignores packets outside multitouch mode entirely; no explicit checksum or packet-length validation beyond `i2c_master_recv()` success; wakeup GPIO is requested transiently inside the wake helper rather than stored.

## `sources/bpf-next/drivers/input/touchscreen/egalax_ts_serial.c`
- Purpose: serio/RS232 driver for EETI eGalax serial protocol with 5- or 6-byte packets depending on pressure bit.
- Important symbols: `egalax_interrupt()` treats bit 7 of first byte as framing, chooses packet length from pressure bit, and calls `egalax_process_data()` to reconstruct coordinates at variable resolution.
- Configuration/dependencies: depends on serio protocol `SERIO_EGALAX`; input device exposes only ABS_X/ABS_Y plus BTN_TOUCH.
- Integration role: `connect()` allocates state, opens serio, and registers the input device; all runtime work is in the interrupt parser.
- Risks/study notes: pressure-bearing 6-byte packets are accepted for length purposes but pressure itself is ignored; resynchronization is simple and drops the entire partial frame on unexpected high bit placement.

## `sources/bpf-next/drivers/input/touchscreen/ektf2127.c`
- Purpose: I2C multitouch driver for ELAN eKTF2127/eKTF2132/eKTF2232 controllers, supporting two packet formats (`REPORT` and `REPORT2`).
- Important symbols: `ektf2127_query_dimension()` actively asks the controller for width/height during probe; `ektf2127_report_event()` handles up to 5 contacts with `input_mt_assign_slots()`; `ektf2127_report2_event()` handles a 2-contact compact format with controller-specific `status_shift`.
- Configuration/dependencies: requires IRQ and a mandatory `"power"` GPIO that doubles as on/off control; chip-specific match data only changes `status_shift`; uses touchscreen property parsing.
- Integration role: probe powers controller immediately, reads a hello packet opportunistically, queries panel dimensions, configures MT slots, requests IRQ, then disables IRQ/power until input open.
- Risks/study notes: start/stop only toggle IRQ and power GPIO, with no explicit reinit handshake; unexpected header bytes are logged as errors, but hello/calibration packets are otherwise ignored after probe.

## `sources/bpf-next/drivers/input/touchscreen/elants_i2c.c`
- Purpose: large Elan I2C touchscreen driver supporting EKTH3500/EKTF3624 devices, command/response protocol, calibration, firmware update, packet queue handling, and recovery/IAP mode.
- Important symbols: `struct elants_data` stores firmware/hardware versions, physical dimensions, protocol state, and DMA-safe packet buffer; `elants_i2c_execute_command()` is the core request/response helper; `elants_i2c_initialize()` performs reset/fastboot/hello/version queries; `elants_i2c_irq()` handles queue headers, recalibration completions, and packed MT events; sysfs includes `calibrate`, `update_fw`, `iap_mode`, and version attributes.
- Configuration/dependencies: uses regulators `vcc33`/`vccio`, optional reset GPIO, ACPI/OF chip ID match data, touchscreen properties, MT slots, firmware loading (`elants_i2c_<hw>.bin`), and ACPI logic to refuse binding to I2C-HID devices.
- Integration role: probe powers/reset the controller, validates presence, initializes protocol state, registers MT input and threaded IRQ, and exposes device management sysfs; suspend/resume either send sleep/resume commands or hard power cycle depending on reset-gpio availability.
- Risks/study notes: driver always returns success from `elants_i2c_initialize()` after setting `iap_mode`, so probe can succeed in recovery mode; firmware update path is complex, stateful, and timing-sensitive; resume paths often ignore errors from reinitialization/calibration helpers.

## `sources/bpf-next/drivers/input/touchscreen/elo.c`
- Purpose: serio driver covering four distinct legacy Elo serial protocols: modern 10-byte plus older 6-, 4-, and 3-byte variants.
- Important symbols: protocol-specific parsers `elo_process_data_10/6/3`; `elo_command_10()` sends command frames and waits for ACK/response using completion plus `serio_pause_rx`; `elo_setup_10()` queries controller identity and configures axes/pressure.
- Configuration/dependencies: depends on serio protocol `SERIO_ELO`; device ID `serio->id.id` selects protocol flavor and thus parsing/axis ranges.
- Integration role: `connect()` opens the serio port, possibly performs 10-byte protocol setup, then registers the input device; command path is only used for the 10-byte devices.
- Risks/study notes: 10-byte command mode multiplexes normal touch, ACK, and response packets through one stream, so state tracking via `expected_packet` is critical; older protocol parsers rely purely on framing bits and have no checksum.

## `sources/bpf-next/drivers/input/touchscreen/exc3000.c`
- Purpose: I2C multitouch driver for EETI EXC3000-family controllers, including vendor-query sysfs and multi-frame touch report assembly.
- Important symbols: `exc3000_read_frame()` issues a fixed 2-byte read command then expects a 66-byte frame with embedded length; `exc3000_handle_mt_event()` can fetch a second frame when more than 5 contacts are active; `exc3000_vendor_data_request()` serializes vendor queries using a completion signaled by vendor event IRQs.
- Configuration/dependencies: optional reset GPIO and optional `vdd` regulator, MT slots up to 10, device-specific max coordinate range from match data, sysfs attrs `fw_version`, `model`, `type`.
- Integration role: probe resets/powers device, registers input and IRQ, then performs a few vendor query retries to confirm responsiveness and expose model info.
- Risks/study notes: the driver uses a timer to force slot release after partial/failed reads to avoid stuck contacts; vendor requests reuse the same IRQ/data path as touch events, so query serialization via `query_lock` is important.

## `sources/bpf-next/drivers/input/touchscreen/fsl-imx25-tcq.c`
- Purpose: platform driver for the i.MX25 TCQ touchscreen conversion queue hardware attached to the ADC, implementing 4-wire resistive sampling in hardware-assisted sequences.
- Important symbols: `imx25_setup_queue_cfgs()` programs precharge/touch-detect/X/Y measurement queue entries; `mx25_tcq_irq()` handles pen-down/FIFO-ready/error conditions; `mx25_tcq_create_event_for_4wire()` averages queued samples and validates pre/post touch threshold.
- Configuration/dependencies: depends on parent `mx25_tsadc` MFD state (`regs`, `clk`), regmap over MMIO, OF properties `fsl,wires`, optional `fsl,pen-threshold`, `fsl,settling-time-ns`, `fsl,pen-debounce-ns`; only 4-wire mode is supported.
- Integration role: input open enables the ADC clock, initializes queue hardware, and re-enables touch detection; threaded IRQ drains FIFO samples and emits `ABS_X/ABS_Y/BTN_TOUCH`.
- Risks/study notes: `sample_count` defaults to 3 and is not DT-configurable in visible code; recovery from FIFO over/underrun resets back to touch detection rather than trying to salvage queued data.

## `sources/bpf-next/drivers/input/touchscreen/fujitsu_ts.c`
- Purpose: simple serio/RS232 driver for 5-byte Fujitsu touchscreen frames.
- Important symbols: `fujitsu_interrupt()` uses bit 7 framing rules, reconstructs 14-bit-ish coordinates from paired 7-bit bytes, and maps first-byte status bits to BTN_TOUCH.
- Configuration/dependencies: depends on serio protocol `SERIO_FUJITSU`; exposes ABS_X/ABS_Y with fixed 0..4096 ranges.
- Integration role: `connect()` allocates state, opens serio, and registers input device; disconnect unregisters and frees classic non-devm resources.
- Risks/study notes: parser is intentionally minimal, with no checksum or calibration handling; calibration-mode and “no coordinate correction” bits documented in comments are ignored by runtime logic.
