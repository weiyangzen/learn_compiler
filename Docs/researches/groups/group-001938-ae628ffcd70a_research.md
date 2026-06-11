## `sources/bpf-next/drivers/iio/adc/vf610_adc.c`
- Purpose: IIO platform driver for Freescale/NXP VF610/i.MX6SX ADC blocks, supporting direct reads, triggered-buffer capture, conversion-mode control, and a temperature channel.
- Important symbols/config: `struct vf610_adc` holds MMIO/clock/regulator state plus completion and scan buffer; `struct vf610_adc_feature` caches mode, divider, averaging, resolution, and sample-time choices. Register programming is split across `vf610_adc_cfg_post_set()`, `vf610_adc_sample_set()`, `vf610_adc_cfg_set()`, and `vf610_adc_hw_init()`.
- Dependencies: platform bus, OF match (`fsl,imx6sx-adc`, `fsl,vf610-adc`), clock/regulator APIs, IIO core/buffer/trigger helpers, IRQ completion flow, firmware properties `fsl,adck-max-frequency` and `min-sample-time`.
- Integration role: exposes per-channel raw voltage reads, scale/sample-frequency attributes, `conversion_mode` enum sysfs control, and buffered one-hot scan capture with timestamps.
- Risks: temperature conversion uses fixed `VF610_VTEMP25_3V3` calibration constants even though `vref_uv` is runtime-read; `vf610_write_raw()` updates sampling configuration without taking `info->lock`; sample-rate table depends on `max_adck_rate` firmware data and defaults conservatively if absent.
- Study notes: rate computation is hardware-specific and worth tracing first (`vf610_adc_calculate_rates()`); suspend/resume fully disables regulator/clock and re-runs hardware init on resume.

## `sources/bpf-next/drivers/iio/adc/viperboard_adc.c`
- Purpose: minimal USB-backed IIO ADC driver for the Nano River Viperboard, exposing four raw voltage channels.
- Important symbols/config: `struct vprbrd_adc_msg` is the control-transfer payload; `vprbrd_iio_read_raw()` sends `VPRBRD_ADC_CMD_GET` then reads the reply from the shared `vb->buf`.
- Dependencies: parent `vprbrd` MFD/USB device (`linux/mfd/viperboard.h`), platform child device, IIO direct mode only.
- Integration role: thin adapter from Viperboard USB control messages to IIO `RAW` reads; no buffering, scaling, or events.
- Risks: error handling keeps `*val = admsg->val` before final USB receive error check; correctness relies on parent-level serialization via `vb->lock` and shared buffer ownership.
- Study notes: this file is intentionally small; most protocol constants and lifecycle behavior live in the parent Viperboard MFD code, not here.

## `sources/bpf-next/drivers/iio/adc/xilinx-ams.c`
- Purpose: IIO driver for Xilinx ZynqMP AMS, covering PS, PL, and controller-side monitor channels plus threshold events.
- Important symbols/config: `struct ams` tracks three MMIO windows, alarm masks, delayed unmask work, and locks. Channel construction is macro-heavy (`AMS_PS_CHAN_*`, `AMS_PL_CHAN_*`, `AMS_CTRL_CHAN_*`). Firmware parsing dynamically builds channels from compatible fwnodes and optional external PL auxiliary channel nodes.
- Dependencies: platform/OF or generic fwnode firmware, clock, IRQ, delayed work, IIO events, `fwnode_iomap()` child mappings for `"xlnx,zynqmp-ams"`, `"xlnx,zynqmp-ams-ps"`, and `"xlnx,zynqmp-ams-pl"`.
- Integration role: provides raw reads, scale/offset reporting, labels, event enable/value controls, interrupt-driven alarm delivery, and continuous sequencing across PS/PL sensor groups.
- Risks: event-to-channel lookup assumes hardware event IDs always map to a declared channel; unmask logic is nontrivial because alarms are level-sensitive and temporarily masked in IRQ context; runtime scale for PL user supplies depends on `CONFIG4` bits.
- Study notes: the main control flow is `ams_parse_firmware()` -> `ams_init_device()` -> `ams_enable_channel_sequence()`. Alarm masking/unmasking is the hardest part and mirrors the same pattern used in XADC.

## `sources/bpf-next/drivers/iio/adc/xilinx-xadc-core.c`
- Purpose: main IIO driver for Xilinx XADC/SYSMON across Zynq FIFO interface, AXI-XADC, and UltraScale system monitor variants.
- Important symbols/config: `struct xadc_ops` abstracts transport-specific register access, setup, IRQ handling, alarm updates, DCLK rate, and temperature calibration. Core logic covers channel templates, DT parsing, buffer/trigger setup, samplerate control, external mux handling, and per-platform IRQ paths.
- Dependencies: companion local header/events file, platform/OF match data, clock API, IIO triggered buffers/triggers/events, optional IRQ for AXI variants (`XADC_FLAGS_IRQ_OPTIONAL`).
- Integration role: unifies several hardware front-ends under one IIO interface with direct reads, threshold events, samplerate control, optional buffered EOS-trigger capture, and two software-visible triggers (`convst`, `samplerate`) for buffered-capable variants.
- Risks: Zynq transport depends on asynchronous FIFO completion and delayed re-unmasking of level-sensitive alarms; samplerate is forcibly capped at `150000` SPS to avoid interrupt storms; channel/event availability changes when IRQ is absent.
- Study notes: read this with `xilinx-xadc.h` and `xilinx-xadc-events.c`. The transport split is the organizing principle: Zynq FIFO path, AXI path, then shared channel/buffer logic.

## `sources/bpf-next/drivers/iio/adc/xilinx-xadc-events.c`
- Purpose: shared XADC threshold-event mapping and sysfs event configuration/value handling.
- Important symbols/config: `xadc_event_to_channel()`, `xadc_get_threshold_offset()`, and `xadc_get_alarm_mask()` encode the translation between hardware threshold/alarm indices and IIO channels/events. `xadc_write_event_value()` also maintains derived temperature hysteresis registers.
- Dependencies: shared `struct xadc` from the local header, IIO event API, low-level register access callbacks from the core driver.
- Integration role: isolates alarm/threshold policy from the bus/transport code so both Zynq and AXI variants reuse one event implementation.
- Risks: mapping is index-based against the channel template layout, so channel ordering changes in the core must stay compatible; temperature hysteresis is stored relative in software but programmed as an absolute lower threshold in hardware.
- Study notes: this file explains why alarm bit ordering must be transformed differently in Zynq vs AXI interrupt handlers.

## `sources/bpf-next/drivers/iio/adc/xilinx-xadc.h`
- Purpose: shared ABI/header for the XADC driver family.
- Important symbols/config: `struct xadc`, `struct xadc_ops`, inline locked/unlocked register helpers, register addresses for XADC hardmacro configuration/thresholds, alarm masks, and sequencing constants.
- Dependencies: IIO forward declarations plus mutex/spinlock/interrupt primitives.
- Integration role: central contract between `xilinx-xadc-core.c` and `xilinx-xadc-events.c`; also captures device-family differences via `enum xadc_type` and ops callbacks.
- Risks: many channel/event mappings in the C files rely on these register/alarm constants staying synchronized with hardware documentation.
- Study notes: start here for register naming and shared state layout before reading the two implementation files.

## `sources/bpf-next/drivers/iio/addac/Kconfig`
- Purpose: Kconfig menu for IIO analog-in/analog-out combined devices.
- Important symbols/config: `AD74115`, `AD74413R`, and `STX104` tristates with bus/platform dependencies and selected helper subsystems (`CRC8`, `IIO_TRIGGERED_BUFFER`, `REGMAP_SPI`, GPIO/I8254 helpers).
- Dependencies: Linux Kconfig subsystem; build-time gating only.
- Integration role: declares which ADDAC drivers can be enabled and which helper subsystems they pull in.
- Risks: feature exposure is entirely build-time; `STX104` is constrained to `PC104 && X86`.
- Study notes: entries are alphabetized and match the corresponding `Makefile` objects.

## `sources/bpf-next/drivers/iio/addac/Makefile`
- Purpose: build glue for ADDAC drivers.
- Important symbols/config: object selection lines for `ad74115.o`, `ad74413r.o`, and `stx104.o`.
- Dependencies: corresponding `CONFIG_*` symbols from the local Kconfig.
- Integration role: ties each enabled driver into the IIO ADDAC subtree build.
- Risks: none beyond keeping Kconfig/Makefile lists synchronized.
- Study notes: alphabetized ordering is explicitly enforced by comment.

## `sources/bpf-next/drivers/iio/addac/ad74115.c`
- Purpose: SPI/regmap IIO driver for AD74115H configurable input/output device, combining DAC, dual ADC paths, GPIOs, comparator GPIO, firmware-driven mode selection, and buffered ADC capture.
- Important symbols/config: `struct ad74115_state` owns SPI/regmap state, trigger/buffer plumbing, GPIO chips, and mode flags. `ad74115_fw_prop` plus large property tables drive register setup from firmware. Channel sets are mode-specific via `ad74115_channels_map`. ADC buffered capture builds a pipelined SPI message in `ad74115_update_scan_mode()`.
- Dependencies: SPI, custom regmap bus ops with CRC8 framing, regulators, optional reset GPIO, optional named IRQ `adc_rdy`, IIO triggered buffers, GPIO chip API, firmware properties under `adi,*`.
- Integration role: one driver serves many electrical personalities by selecting `adi,ch-func`, configuring ADC/DAC/comparator behavior from DT properties, and then exposing only the relevant IIO/GPIO interfaces.
- Risks: `ad74115_set_comp_debounce()` computes an index `i` but programs the raw requested debounce `val`, which looks suspicious for a field that otherwise uses lookup indices; many behaviors depend on firmware property validity, especially `adi,conv2-range-microvolt`, threshold mode vs `avdd`, and GPIO mode selections.
- Study notes: the setup path is the key: reset -> apply firmware properties -> configure GPIO/comparator chips -> derive mode-specific IIO channels -> optional IRQ/triggered buffer. The SPI read pipeline mirrors the AD74413R driver.

## `sources/bpf-next/drivers/iio/addac/ad74413r.c`
- Purpose: SPI/regmap IIO driver for AD74412R/AD74413R quad-channel software-configurable I/O devices with optional HART support, GPIO/GPO/comparator exposure, and triggered ADC capture.
- Important symbols/config: `struct ad74413r_state` tracks per-channel function config, GPIO mappings, shunt/reference data, and buffered SPI message state. `ad74413r_channels_map` selects per-channel IIO layouts from function enums defined in the DT binding header. CRC-framed register access is implemented manually on top of SPI.
- Dependencies: SPI, DT binding constants from `dt-bindings/iio/addac/adi,ad74413r.h`, regulators (`refin`), optional reset GPIO, IRQ-driven conversion completion, IIO triggered buffers, GPIO chip API.
- Integration role: parses each child channel node, programs hardware mode per channel, builds a flattened multi-channel IIO device, and optionally exposes GPO and comparator lines as GPIO chips.
- Risks: `ad74413r_gpio_set_multiple()` tests `if (*bits & offset)` instead of `BIT(offset)`, which is suspicious and may mis-handle multi-bit writes; buffered single-shot reads assume IRQ availability, unlike AD74115’s polling fallback.
- Study notes: architecture is per-channel rather than single global mode. Read `ad74413r_parse_channel_config()` and `ad74413r_setup_channels()` first to understand how firmware shape becomes IIO/GPIO shape.

## `sources/bpf-next/drivers/iio/addac/stx104.c`
- Purpose: ISA/PC104 IIO driver for Apex STX104, combining ADC, DAC, GPIO-backed DIO, and an i8254 timer block.
- Important symbols/config: two regmaps split control vs 16-bit data ports; channel tables differ for single-ended vs differential ADC mode; `stx104_read_raw()` performs channel select, software trigger, poll-for-conversion, and data read under a mutex.
- Dependencies: ISA driver model, MMIO-on-ioport regmap support, `gpio-regmap`, `i8254` regmap helper, module parameter `base[]` for board I/O port addresses.
- Integration role: one probe sets up IIO channels, a GPIO regmap device for DIO bits, and an i8254 child via shared port space. Hardware mode is inferred from `STX104_ADC_STATUS`.
- Risks: board discovery is entirely manual via module parameters; ADC conversion timeout is very large because it follows datasheet maximum frame timing; gain writes overwrite the full ADC configuration register, so only gain bits are preserved by design.
- Study notes: this file is a good example of legacy ISA integration using regmap access tables to constrain legal I/O-port accesses.

## `sources/bpf-next/drivers/iio/afe/Kconfig`
- Purpose: Kconfig menu for analog front-end helper drivers.
- Important symbols/config: single `IIO_RESCALE` tristate.
- Dependencies: none beyond IIO core.
- Integration role: exposes a generic rescaler pseudo-device that wraps another IIO channel.
- Risks: none in this file.
- Study notes: the menu is intentionally small; all interesting behavior is in `iio-rescale.c`.

## `sources/bpf-next/drivers/iio/afe/Makefile`
- Purpose: build glue for AFE drivers.
- Important symbols/config: `obj-$(CONFIG_IIO_RESCALE) += iio-rescale.o`.
- Dependencies: local Kconfig symbol.
- Integration role: compiles the rescale pseudo-driver when enabled.
- Risks: none.
- Study notes: single-object Makefile.

## `sources/bpf-next/drivers/iio/afe/iio-rescale.c`
- Purpose: generic IIO wrapper that rescales another IIO channel to model voltage dividers, shunts, current-sense amplifiers, RTDs, and temperature transducers.
- Important symbols/config: `rescale_process_scale()` and `rescale_process_offset()` are exported helpers; `struct rescale_cfg` plus `rescale_match[]` select property parsers by compatible string. `rescale_probe()` dynamically mirrors ext_info from the source channel.
- Dependencies: platform device + OF compatible, consumer-side IIO channel API, `linux/iio/afe/rescale.h`, integer math helpers (`gcd`, overflow checks).
- Integration role: behaves like a synthetic one-channel IIO device layered on a source channel, adjusting scale/offset/raw semantics without touching the provider driver.
- Risks: behavior depends on source-channel capabilities; processed-only sources disable `read_avail` semantics and force a 1:1 base scale before rescaling; arithmetic carefully avoids overflow but returns mixed IIO value encodings depending on source scale type.
- Study notes: this is a reusable transformation layer, not hardware access code. The compatible-specific property parsers are the main extension points.

## `sources/bpf-next/drivers/iio/amplifiers/Kconfig`
- Purpose: Kconfig menu for gain amplifiers/attenuators in the IIO tree.
- Important symbols/config: `AD8366`, `ADA4250`, `ADL8113`, `HMC425` tristates with their bus/GPIO/regmap requirements.
- Dependencies: Kconfig only.
- Integration role: enables/disables amplifier-class drivers and pulls required helper subsystems.
- Risks: none in-file.
- Study notes: `AD8366` is the entry relevant to the source subset here and intentionally covers multiple compatible parts.

## `sources/bpf-next/drivers/iio/amplifiers/Makefile`
- Purpose: build glue for amplifier drivers.
- Important symbols/config: object lines for `ad8366.o`, `ada4250.o`, `adl8113.o`, `hmc425a.o`.
- Dependencies: matching Kconfig symbols.
- Integration role: compiles enabled amplifier drivers into the kernel/module set.
- Risks: none.
- Study notes: alphabetized, matching local Kconfig comments.

## `sources/bpf-next/drivers/iio/amplifiers/ad8366.c`
- Purpose: SPI IIO driver for AD8366 and several related digitally controlled gain/attenuation parts that expose a programmable hardware gain/attenuation code.
- Important symbols/config: `struct ad8366_info` captures device-specific gain range/step/channel count and optional bit-packing function. `ad8366_write_code()` serializes the channel codes according to part-specific wire format (`ad8366_pack_code()`, `adrf5731_pack_code()`, `hmc271_pack_code()`).
- Dependencies: SPI, optional enable GPIO, optional reset controller, regulator `vcc`, IIO direct mode.
- Integration role: provides a uniform `IIO_CHAN_INFO_HARDWAREGAIN` interface across several Analog Devices/Hittite parts with different code packing and gain step semantics.
- Risks: step sign conventions vary by part, so conversion logic relies on `gain_step > 0` vs negative-step devices being set up correctly in `ad8366_info`; initial probe writes whatever zero-initialized code means for the chosen part.
- Study notes: despite the filename, this is a multi-chip family driver. The interesting abstraction is the per-chip `ad8366_info` table, not the IIO plumbing.
