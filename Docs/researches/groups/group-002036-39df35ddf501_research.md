## `sources/bpf-next/drivers/input/touchscreen/raspberrypi-ts.c`
- Purpose: platform touchscreen driver that polls a GPU/firmware-owned DMA buffer and reports multitouch events into the input subsystem.
- Key symbols/config: `struct rpi_ts_regs` mirrors the firmware register layout; `RPI_TS_NPOINTS_REG_INVALIDATE` is the host/firmware handshake sentinel; `rpi_ts_poll()` decodes 12-bit X/Y, 4-bit touch IDs, and tracks releases via `known_ids`.
- Dependencies/integration: depends on Raspberry Pi firmware mailbox API (`devm_rpi_firmware_get`, `rpi_firmware_property`), coherent DMA, `input_mt_*`, and DT match `"raspberrypi,firmware-ts"`.
- Risks/study notes: firmware interface is implicit and tightly ABI-coupled to `struct rpi_ts_regs`; `touchbuf` truncates `dma_addr_t` to `u32`; polling at 17 ms trades latency for simplicity and can miss transient states if firmware/update cadence changes.

## `sources/bpf-next/drivers/input/touchscreen/raydium_i2c_ts.c`
- Purpose: full-featured I2C touchscreen driver with normal reporting, bootloader detection, in-field firmware update, calibration, and suspend/resume support.
- Key symbols/config: `raydium_i2c_send/read()` enforce page-switch + transfer atomicity; `struct raydium_info`/`struct raydium_data_info` define controller metadata; `raydium_i2c_fw_update()` loads `raydium_%#04x.fw`; sysfs attributes expose versions, boot mode, update, calibration.
- Dependencies/integration: uses raw I2C (not regmap by design), regulators `avdd`/`vccio`, optional reset GPIO, threaded IRQ, firmware loader, ACPI/OF IDs, PM sleep ops, multitouch input slots.
- Risks/study notes: driver is highly protocol-specific and bootloader-heavy, so firmware ABI drift is the main risk; IRQ is disabled during update, and boot mode recovery paths matter; CRC/checksum handling is custom and worth tracing alongside packet layout and firmware file format.

## `sources/bpf-next/drivers/input/touchscreen/resistive-adc-touch.c`
- Purpose: generic resistive touchscreen frontend over IIO ADC channels, reporting single-touch X/Y and optional pressure.
- Key symbols/config: `grts_get_properties()` maps `io-channel-names` for `x`, `y`, `pressure` or `z1/z2`; `grts_cb()` converts samples and computes pressure from plate resistance when only `z1/z2` exist.
- Dependencies/integration: depends on IIO consumer callbacks (`iio_channel_get_all_cb`), touchscreen property parsing, platform/OF binding `"resistive-adc-touch"`, and standard single-touch input reporting.
- Risks/study notes: assumes at most four channels (`GRTS_MAX_CHANNELS`); pressure calculation is sensitive to `touchscreen-x-plate-ohms` and ADC scaling assumptions; no filtering beyond upstream IIO sampling.

## `sources/bpf-next/drivers/input/touchscreen/rohm_bu21023.c`
- Purpose: ROHM BU21023/24 dual-touch resistive controller driver with firmware download, manual calibration, and runtime axis transform controls.
- Key symbols/config: large register map drives initialization; `rohm_ts_manual_calibration()` iteratively tunes calibration registers; `rohm_ts_load_firmware()` loads `bu21023.bin`; sysfs `swap_xy`, `inv_x`, `inv_y` toggle bits in `COMMON_SETUP2`.
- Dependencies/integration: I2C SMBus plus raw transfer, threaded IRQ, firmware loader, MT slot assignment, sysfs attribute groups.
- Risks/study notes: many hard-coded panel/default tuning constants are board-sensitive; calibration/firmware flows have many register writes and retry loops, so hardware errata handling is central; open/close lazily powers the chip, meaning first-use path is important.

## `sources/bpf-next/drivers/input/touchscreen/s6sy761.c`
- Purpose: Samsung S6SY761 I2C multitouch driver with regulator power sequencing, event-stack parsing, runtime PM, and a small sysfs surface.
- Key symbols/config: event parsing hinges on `S6SY761_EVENT_SIZE`, event IDs, and packed coordinate fields; `s6sy761_power_on()` validates boot-complete and application mode; sysfs exposes `devid`.
- Dependencies/integration: uses bulk regulators `vdd`/`avdd`, SMBus block reads plus plain I2C for multi-event fetches, OF match `"samsung,s6sy761"`, MT slots, runtime/system PM.
- Risks/study notes: reporting functions call `input_sync()` per event rather than only per frame, which is unusual and worth verifying semantically; `touchscreen_parse_properties()` fills `prop`, but coordinate reporting bypasses `touchscreen_report_pos()`/`touchscreen_set_mt_pos()`, so inversion/swap properties are not applied in the visible path.

## `sources/bpf-next/drivers/input/touchscreen/silead.c`
- Purpose: Silead I2C touchscreen driver with firmware upload, optional pen support, ACPI/DT quirks, and resume-time recovery.
- Key symbols/config: `silead_ts_setup()` sequences reset/init/load/startup; firmware name comes from ACPI/ID or `firmware-name`; `silead_ts_load_fw()` optionally falls back to EFI-embedded firmware and applies `silead,efi-fw-min-max`.
- Dependencies/integration: depends on regulators `vddio`/`avdd`, optional power GPIO, firmware loader/platform fallback, ACPI + OF matching, MT slots, optional pen input device.
- Risks/study notes: firmware is mandatory for normal operation and calibration differs between filesystem and EFI copies; pen support is explicitly disabled for EFI fallback; `silead_ts_request_pen_input_dev()` appears to set `data->input->id.bustype` instead of `pen_input->id.bustype`, which is a visible bug candidate.

## `sources/bpf-next/drivers/input/touchscreen/sis_i2c.c`
- Purpose: SiS 9200-family multitouch I2C driver that parses controller packets with optional area, pressure, scan-time, and CRC.
- Key symbols/config: `sis_read_packet()` decodes report type/layout and validates CRC for touch packets; `sis_ts_report_contact()` maps controller IDs into MT slots and scales area; `sis_ts_handle_packet()` handles multi-packet tails.
- Dependencies/integration: raw I2C receive, optional attention/reset GPIOs, threaded IRQ, OF match `"sis,9200-ts"`, MT slot tracking via `input_mt_get_slot_by_key()`.
- Risks/study notes: packet parsing is compact but format-sensitive; second packet handling assumes up to five contacts in the first packet; error paths mostly abort the frame, so malformed traffic can drop events without local recovery.

## `sources/bpf-next/drivers/input/touchscreen/st1232.c`
- Purpose: Sitronix ST1232/ST1633 I2C multitouch driver with firmware-version sysfs, optional touch overlays, and simple power gating via reset GPIO.
- Key symbols/config: `struct st_chip_info` abstracts ST1232 vs ST1633 capabilities; `st1232_ts_read_resolution()` and `st1232_ts_parse_and_report()` decode device registers; touch-overlay hooks can override coordinate mapping.
- Dependencies/integration: raw I2C transfers, optional reset GPIO, input MT tracking, `touch_overlay_*` helpers, OF/I2C matching, PM sleep ops.
- Risks/study notes: `have_z` handling reads z data from `read_buf[i + 6]`, tied to the controller’s packed layout and worth checking against datasheet; touch overlay integration changes effective coordinate space; PM QoS latency request is added/removed dynamically based on active contacts.

## `sources/bpf-next/drivers/input/touchscreen/stmfts.c`
- Purpose: STMicroelectronics FTS I2C touchscreen driver with multitouch, hover, touchkeys, LED regulator support, sysfs status/config inspection, and runtime/system PM.
- Key symbols/config: `stmfts_parse_events()` dispatches 8-byte event records; `stmfts_command()` waits on `cmd_done` completion triggered by controller-ready/status events; `hover_enable` sysfs toggles hover sensing live.
- Dependencies/integration: regulators `vdd`/`avdd`, optional `ledvdd`, threaded IRQ requested `NO_AUTOEN`, runtime PM, LED class device, OF match `"st,stmfts"`, MT input.
- Risks/study notes: event handlers sync per event instead of per whole frame; power-on assumes IRQ delivery is functional before command completions can resolve; hover/key features are optional and guarded by runtime state plus mutex.

## `sources/bpf-next/drivers/input/touchscreen/stmpe-ts.c`
- Purpose: touchscreen child driver for STMPE MFD chips, using the STMPE ADC/FIFO touchscreen block.
- Key symbols/config: `stmpe_init_hw()` programs averaging, delays, Z fraction, drive current, FIFO threshold, and XYZ mode; IRQ handler disables TSC, reads one XYZ sample, flushes FIFO, reenables TSC, and schedules delayed release polling.
- Dependencies/integration: tightly coupled to STMPE core helpers (`stmpe_enable`, `stmpe_set_bits`, `stmpe_block_read`, `stmpe811_adc_common_init`), platform child IRQ `"FIFO_TH"`, single-touch input with `touchscreen_parse_properties()`.
- Risks/study notes: comments document silicon/FIFO bugs and the driver works around them by disabling TSC during reads plus delayed polling for release; release logic depends on `INT_STA` polling heuristics rather than clean hardware edge semantics.

## `sources/bpf-next/drivers/input/touchscreen/sun4i-ts.c`
- Purpose: Allwinner sun4i/sun5i/sun6i resistive touchscreen and SoC temperature driver sharing one controller block.
- Key symbols/config: register programming in `sun4i_ts_probe()` sets ADC timing, sensitivity, filtering, temperature period, and TP mode; `sun4i_ts_irq_handle_input()` ignores the first post-release sample to avoid stale coordinates.
- Dependencies/integration: MMIO platform driver, hwmon + thermal registration, optional touchscreen input gated by DT property `allwinner,ts-attached`, OF compatibles for multiple SoCs.
- Risks/study notes: driver intentionally exposes only single-touch despite hardware dual-touch hints; temperature conversion constants vary by compatible and are partly heuristic; input IRQ masking is changed in open/close while temperature IRQ stays active.

## `sources/bpf-next/drivers/input/touchscreen/sur40.c`
- Purpose: combined USB multitouch + V4L2 video driver for Microsoft/Samsung SUR40 PixelSense, exposing contact blobs as input and the IR image stream as video capture.
- Key symbols/config: `sur40_poll()` bulk-reads blob packets from endpoint `0x86`; `sur40_process_video()` reads image headers from `0x82` and DMA-scatters full frames into vb2 buffers; V4L2 controls map to vendor USB poke commands for brightness/contrast/gain/backlight preprocessing.
- Dependencies/integration: USB bulk/control transfers, input polling, MT slots, V4L2 device/video node, vb2 DMA-SG queueing, module parameters for initial controls.
- Risks/study notes: protocol is reverse-engineered and command comments explicitly warn about EEPROM corruption risk from wrong USB recipient types; one polled path services both touch and video, so timing/throughput interactions matter; packet/frame integrity checks are minimal but present.

## `sources/bpf-next/drivers/input/touchscreen/surface3_spi.c`
- Purpose: SPI driver for Surface 3 N-trig/Microsoft touchscreen and pen, exposing separate touch and pen input devices.
- Key symbols/config: fixed 264-byte packet reads; packet type `0xd2` is touch and `0x16` is pen; touch packets carry up to 13 finger records and pen packets carry pressure/tool state with rubber detection.
- Dependencies/integration: SPI mode 0, two reset/power GPIOs acquired by index, threaded IRQ, ACPI match `"MSHW0037"`, MT slot assignment for touch and direct-pointer pen input.
- Risks/study notes: packet framing is hard-coded via a magic header and undocumented status bits; no explicit checksum/length validation beyond header/type; power sequencing simply toggles both GPIOs with delays, so device-specific timing assumptions are embedded.

## `sources/bpf-next/drivers/input/touchscreen/sx8654.c`
- Purpose: Semtech SX8650/SX8654/SX8655/SX8656 resistive touchscreen driver over I2C, supporting both newer chips with release IRQs and SX8650 fallback via timer-based release.
- Key symbols/config: `struct sx865x_data` parameterizes chip behavior (`cmd_manual`, channel mask, IRQ handler); `sx8654_open()/close()` switch between pen-triggered and manual modes; `sx8650_irq()` parses qualified channel words, while `sx8654_irq()` reads packed X/Y bytes and explicit release interrupts.
- Dependencies/integration: SMBus/I2C, optional reset GPIO, OF/I2C ID tables, input single-touch plus `touchscreen_parse_properties()`, timer for old-chip pen release.
- Risks/study notes: mixed chip support is cleanly table-driven but packet formats differ significantly; open/close own IRQ enablement, so device only reports while input device is open; SX8650 release depends on timeout heuristics rather than hardware signaling.

## `sources/bpf-next/drivers/input/touchscreen/ti_am335x_tsc.c`
- Purpose: TI AM335x TSCADC touchscreen front-end, programming sequencer steps to gather X/Y/Z samples and reporting filtered single-touch coordinates plus pressure.
- Key symbols/config: `titsc_step_config()` lays out sequencer steps dynamically from DT wire configuration/readout count; `titsc_read_coordinates()` averages or trimmed-averages samples; pressure uses the classic 4-wire formula based on `x_plate_resistance`.
- Dependencies/integration: tightly coupled to `ti_am335x_tscadc` MFD/shared ADC block, DT properties (`ti,wires`, `ti,x-plate-resistance`, `ti,coordinate-readouts`, `ti,wire-config`, `ti,charge-delay`), shared IRQ handling, system wake IRQ.
- Risks/study notes: wire mapping is nontrivial and validated against `config_pins`; the code still supports the misspelled legacy property `ti,coordiante-readouts`; pressure computation is skipped if `z1`/`z2` are zero and only values within 12-bit range are reported.

## `sources/bpf-next/drivers/input/touchscreen/touchit213.c`
- Purpose: simple RS-232 driver for Sahara TouchIT-213, decoding fixed 5-byte packets into absolute X/Y plus touch state.
- Key symbols/config: packet format uses a status byte with `0x80` framing and a low touch bit; interrupt handler accumulates five bytes, validates synchronization on byte 0, then reports `(x_msb<<7)|x_lsb` and `(y_msb<<7)|y_lsb`.
- Dependencies/integration: serio RS232 subsystem, plain single-touch input device registration keyed by `SERIO_TOUCHIT213`.
- Risks/study notes: no checksum or timeout recovery beyond first-byte resynchronization; `csum` field exists in `struct touchit213` but is unused in visible code.

## `sources/bpf-next/drivers/input/touchscreen/touchright.c`
- Purpose: simple RS-232 Touchright driver parsing 5-byte packets into 9-bit X/Y and touch state.
- Key symbols/config: framing requires byte 0 masked with `TR_FORMAT_STATUS_MASK` to equal `0x40`; once `TR_LENGTH` bytes arrive, X and Y are reconstructed from shifted payload bytes and reported with `BTN_TOUCH`.
- Dependencies/integration: serio RS232, single-touch input registration under `SERIO_TOUCHRIGHT`.
- Risks/study notes: unlike `touchit213`, the handler only advances when the first byte currently looks like a status byte, so desynchronization handling is very minimal; no pressure or filtering support exists.

## `sources/bpf-next/drivers/input/touchscreen/touchwin.c`
- Purpose: RS-232 driver for Touchwindow devices that idle by streaming zeros and emit 3-byte touch packets.
- Key symbols/config: `tw_interrupt()` treats nonzero bytes as an active 3-byte sample and zero as release; packet validity only checks that the two Y bytes match.
- Dependencies/integration: serio RS232, single-touch absolute input registration under `SERIO_TOUCHWIN`.
- Risks/study notes: protocol handling is intentionally lightweight and assumes zeros are never valid coordinate bytes during an active packet; duplicate-Y check is the only integrity guard.

## `sources/bpf-next/drivers/input/touchscreen/tps6507x-ts.c`
- Purpose: touchscreen driver layered on the TPS6507x PMIC ADC/TSC block, implemented as a polled input device.
- Key symbols/config: `tps6507x_adc_conversion()` programs `TSCMODE`, starts conversion, polls `ADCONFIG`, and reconstructs 10-bit values from result registers; `tps6507x_ts_poll()` uses pressure thresholding, then reads X and Y if pressed.
- Dependencies/integration: MFD callbacks `read_dev`/`write_dev`, optional board/platform `touchscreen_init_data`, polled input API, BUS_I2C identity despite being a PMIC subdevice.
- Risks/study notes: interrupt behavior depends on always returning the ADC/TSC block to standby via `tps6507x_adc_standby()`; pressure threshold is static (`min_pressure`) and board-tuned; busy-wait conversion polling is simple but synchronous.
