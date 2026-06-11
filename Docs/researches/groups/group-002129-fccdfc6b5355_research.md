## `sources/bpf-next/drivers/media/i2c/adv7180.c`
- Purpose: V4L2 I2C subdevice driver for ADV7180/7182/7280/7281/7282 analog video decoders, including input routing, TV standard selection/autodetect, streaming power sequencing, optional IRQ-based source-change events, optional MIPI CSI-2 and I2P/VPP side devices.
- Important symbols/configuration: `struct adv7180_state` is the central runtime state; `struct adv7180_chip_info` virtualizes per-chip behavior through `set_std`, `select_input`, and `init`; large register/mode macro set defines analog standards, inputs, IRQ bits, CSI/VPP control, and control ranges. `adv7180_probe()` wires GPIOs, ancillary I2C clients, controls, media pad/entity, reset, IRQ, and async registration; chip tables are selected through `i2c_device_id` / OF match data.
- Dependencies/integration: depends on V4L2 subdev, control, media-entity, GPIO descriptor, OF, IRQ, and SMBus APIs. It integrates as a source pad decoder entity with bus description via `get_mbus_config()`, and exposes controls like brightness/contrast/saturation/hue plus custom fast-switch/test-pattern controls.
- Risks/study notes: register paging is software-cached in `register_page`, so all normal register access must hold `state->mutex`; several helper paths ignore return codes from recommended/required writes, especially CSI/VPP programming and test-pattern paths; `querystd` intentionally refuses while streaming because autodetect reprograms hardware; streaming always powers down first to reconfigure, so sequence correctness is critical to first-frame quality.

## `sources/bpf-next/drivers/media/i2c/adv7183.c`
- Purpose: simpler ADV7183 decoder driver implementing reset, static initialization script, input/output routing, standard programming/autodetect, basic controls, and stream gating through GPIO output-enable.
- Important symbols/configuration: `struct adv7183` stores current standard, routed input/output, GPIOs, and active frame format; `adv7183_init_regs[]` is the hard-coded startup register script; controls map brightness/contrast/saturation/hue to direct register writes, with saturation/hue treated as split 16-bit values.
- Dependencies/integration: depends on `adv7183_regs.h` for register addresses and on external `media/i2c/adv7183.h` for routing enums/constants; integrates as a V4L2 subdev with video and pad ops, but no media-entity pads or async registration flow like newer drivers.
- Risks/study notes: no explicit locking around I2C/register state; `adv7183_writeregs()` ignores per-write failures; autodetect logic uses `*std &= ...` instead of assignment, so callers must initialize `*std` sensibly or results can be surprising; probe labels the OE GPIO consumer name on `reset_pin` twice, suggesting a small copy/paste bug.

## `sources/bpf-next/drivers/media/i2c/adv7183_regs.h`
- Purpose: pure register-definition header for ADV7183, covering control/status registers, VBI-related offsets, saturation/offset registers, timing controls, and other analog decoder configuration points.
- Important symbols/configuration: the file gives the numeric ABI between driver code and hardware, e.g. `ADV7183_IN_CTRL`, `ADV7183_STATUS_1`, `ADV7183_SD_SATURATION_CB/CR`, timing registers, and control blocks used heavily by `adv7183.c`.
- Dependencies/integration: included only as a local hardware map; no logic beyond preprocessor constants and include guard.
- Risks/study notes: this header contains raw addresses only, so behavioral meaning stays in the driver; study it alongside `adv7183_init_regs[]`, `adv7183_log_status()`, and control handlers to understand which parts of the register map are actively exercised.

## `sources/bpf-next/drivers/media/i2c/adv7343.c`
- Purpose: ADV7343 video encoder V4L2 subdevice driver for SD output standard selection and output routing across composite/component/S-Video.
- Important symbols/configuration: `struct adv7343_state` caches several shadow register bytes (`reg00`, `reg01`, `reg02`, `reg35`, `reg80`, `reg82`) so bitfield updates can be composed safely; `stdinfo[]` maps V4L2 standards to hardware SD mode values and FSC words; `adv7343_initialize()` pushes default register pairs from `adv7343_init_reg_val[]` then applies selected output and standard.
- Dependencies/integration: depends on `adv7343_regs.h` and external `media/i2c/adv7343.h` for platform data/output IDs; OF support is limited to parsing endpoint properties into `adv7343_platform_data`, then the driver registers as an async V4L2 subdevice with basic controls.
- Risks/study notes: output programming has dense pdata-dependent bit assembly and little validation of array contents; several `if (!pdata) if (...) else if (...) else ...` branches rely on the dangling-else structure and are easy to misread; no explicit locking exists, so shadow registers assume serialized V4L2 access.

## `sources/bpf-next/drivers/media/i2c/adv7343_regs.h`
- Purpose: register map, standard-info struct, defaults, bit masks, and control ranges for the ADV7343 encoder.
- Important symbols/configuration: `struct adv7343_std_info` defines the standard/FSC translation table shape used in the C driver; macros group hardware programming by register families (`POWER_MODE`, `MODE_SELECT`, `SD_MODE_REG*`, `HD_MODE_REG*`, FSC registers) and by bit semantics such as `SD_STD_MASK`, `YUV_OUTPUT_SELECT`, DAC enables, and control ranges.
- Dependencies/integration: this header is the local hardware contract for `adv7343.c`; it also exposes compile-time constants used to seed cached register shadows.
- Risks/study notes: SD/HD mode bit masks are compact and reused in read-modify-write flows, so bad shadow-state handling in the driver would directly corrupt these fields; the duplicate semantic layers of “default register values” and “software shadow initial values” are worth comparing when studying init behavior.

## `sources/bpf-next/drivers/media/i2c/adv7393.c`
- Purpose: ADV7393 video encoder driver, structurally similar to ADV7343 but tailored to ADV7393 defaults, output power bits, pedestal handling, and control encoding.
- Important symbols/configuration: `struct adv7393_state` mirrors the ADV7343 shadow-register pattern; `stdinfo[]` maps V4L2 SD standards to `standard_val3` and FSC programming; `adv7393_setstd()` writes SD mode, input mode, FSC bytes, and pedestal enable in `SD_MODE_REG2`; `adv7393_setoutput()` selects DAC power/output layout.
- Dependencies/integration: depends on `adv7393_regs.h` and external `media/i2c/adv7393.h`; integrates as a basic I2C V4L2 subdevice without async registration or media-entity pad setup in this file.
- Risks/study notes: unlike ADV7343, probe never async-registers the subdevice, so lifecycle/integration differs; brightness/hue control ranges are signed in V4L2 but encoded by masking/offsetting into unsigned register fields; error handling is mostly immediate write-failure reporting with no rollback of shadow state.

## `sources/bpf-next/drivers/media/i2c/adv7393_regs.h`
- Purpose: local hardware description header for ADV7393 encoder registers, bitfields, defaults, and V4L2 control ranges.
- Important symbols/configuration: defines `struct adv7393_std_info`, SD/HD register offsets, timing register `ADV7393_SD_TIMING_REG0`, FSC registers, DAC output register, and masks for pedestal, DAC output, brightness, hue, and gamma/filter options.
- Dependencies/integration: used by `adv7393.c` to build its standard/output programming and to initialize the register-shadow cache.
- Risks/study notes: many definitions are near-analogs of ADV7343 but with different defaults and naming (`PRPB` vs `PBPR`, different power values, signed control ranges), so mixing the two families mentally is an easy review trap.

## `sources/bpf-next/drivers/media/i2c/adv748x/Makefile`
- Purpose: build glue for the ADV748X multi-file driver, collecting `adv748x-afe.o`, `adv748x-core.o`, `adv748x-csi2.o`, and `adv748x-hdmi.o` into the `adv748x` module.
- Important symbols/configuration: `adv748x-objs` defines the composite object list; `obj-$(CONFIG_VIDEO_ADV748X)` gates compilation on kernel config.
- Dependencies/integration: this file expresses the driver split between core/device management, analog front end, HDMI path, and CSI-2 transmitters.
- Risks/study notes: the object list is the quickest high-level map of driver layering; missing sources in this list would silently drop functionality from the built module.

## `sources/bpf-next/drivers/media/i2c/adv748x/adv748x-afe.c`
- Purpose: ADV748X analog front-end/SDP subdevice implementation for composite analog input, standard detect/programming, controls, pad format reporting, and transmitter power coordination.
- Important symbols/configuration: `adv748x_afe_status()` decodes SDP RO map status into V4L2 signal/standard; `adv748x_afe_std()` translates V4L2 standard IDs to SDP values; `adv748x_afe_s_stream()` selects input then powers the linked CSI transmitter; controls expose brightness/contrast/saturation/hue and free-run test patterns.
- Dependencies/integration: depends on `adv748x.h` helper macros and shared state, especially `sdp_*` register helpers and `adv748x_tx_power()`. It integrates as one source subdevice with eight sink pads and one source pad, and propagates a fixed 14.31818 MHz pixel rate to the linked CSI transmitter.
- Risks/study notes: active format always reports interlaced field output with half-height frames; querying standard is blocked while streaming; input numbers are device-tree-port-derived rather than pure board-local abstraction; control writes always force `sdp_write(state, 0x0e, 0x00)` first, so map-selection assumptions matter.

## `sources/bpf-next/drivers/media/i2c/adv748x/adv748x-core.c`
- Purpose: central ADV748X device driver handling regmap-per-page setup, ancillary I2C clients, device-tree endpoint parsing, reset/init register scripts, TX power sequencing, and subdevice bring-up/teardown.
- Important symbols/configuration: `struct adv748x_reg_value` and `adv748x_write_regs()` drive scripted init; `adv748x_default_addresses[]` defines all secondary page addresses; `adv748x_reset()` performs software reset, assigns page slave addresses, initializes HDMI/AFE cores, resets TXA/TXB, and sets initial datapath state; `adv748x_link_setup()` enforces valid internal routing and lane constraints.
- Dependencies/integration: depends heavily on `adv748x.h` helpers and on the sibling submodules (`adv748x_hdmi_init`, `adv748x_afe_init`, `adv748x_csi2_init`). It bridges the physical multi-page chip into multiple V4L2/media entities linked through the media graph and DT endpoints.
- Risks/study notes: client/regmap setup failure paths rely on later bulk cleanup rather than local unwind; many required-write sequences ignore intermediate readback; link-setup mutates TX lane counts depending on source path, so format/rate issues may actually stem from graph-link state rather than source config.

## `sources/bpf-next/drivers/media/i2c/adv748x/adv748x-csi2.c`
- Purpose: CSI-2 transmitter subdevice layer for ADV748X TXA/TXB, covering internal source linking, format propagation, stream forwarding, lane reporting, pixel-rate control, and async endpoint registration.
- Important symbols/configuration: TXA supports `UYVY8_1X16` and `RGB888_1X24`, TXB only `UYVY8_1X16`; `adv748x_csi2_registered()` creates internal media links to AFE/HDMI and chooses default enabled routes; `adv748x_csi2_set_format()` constrains sink formats and mirrors them to the source pad; `V4L2_CID_PIXEL_RATE` is exported as a control updated by source subdevices.
- Dependencies/integration: depends on shared helpers from `adv748x.h`, especially remote-pad lookup and `adv748x_subdev_init`; registers async endpoints from DT and sits between source subdevices and external CSI-2 consumers.
- Risks/study notes: `adv748x_csi2_s_stream()` is purely delegated to the linked upstream source, so TX behavior is graph-driven; TXA/TXB capability differences are easy to miss; internal registration order matters because links to non-forward-path subdevices are created in the `.registered` callback.

## `sources/bpf-next/drivers/media/i2c/adv748x/adv748x-hdmi.c`
- Purpose: ADV748X HDMI receiver/component-processor subdevice for DV timings handling, input signal detection, EDID storage/programming, RGB output formatting, and HDMI-side controls including internal test patterns.
- Important symbols/configuration: `adv748x_hdmi_video_standards[]` maps known timings to `vid_std`/`v_freq`; `adv748x_hdmi_query_dv_timings()` reconstructs timings from hardware registers; `adv748x_hdmi_set_video_timings()` also adjusts DE offsets for 720p/1080 modes; controls expose brightness/contrast/saturation/hue/test-pattern through CP registers; EDID support stores up to 4 blocks.
- Dependencies/integration: depends on `adv748x.h` for page helpers and on V4L2 DV timings/EDID APIs; integrates as a sink/source subdevice linked internally to TXA and capable of pushing pixel-rate updates to the downstream CSI-2 subdevice.
- Risks/study notes: no interrupt-driven hotplug/timing update path is implemented, so queried timings are sampled/persisted opportunistically; EDID programming is limited to manual cache + repeater-page writes; pattern-generator mode short-circuits timing queries to return programmed timings instead of measured ones.

## `sources/bpf-next/drivers/media/i2c/adv748x/adv748x.h`
- Purpose: shared internal header defining ADV748X page IDs, DT port numbering, pad enums, per-block state structs, register helpers/macros, and function prototypes used across the multi-file driver.
- Important symbols/configuration: `struct adv748x_state` owns all page clients/regmaps plus embedded `hdmi`, `afe`, `txa`, and `txb` sub-states; helper macros like `io_read`, `sdp_write`, `cp_clrset`, `tx_write`, `is_txa`, `is_afe_enabled`, and `adv748x_get_remote_sd()` encode most cross-file coupling.
- Dependencies/integration: included by every ADV748X compilation unit; effectively the ABI between core, HDMI, AFE, and CSI-2 source files.
- Risks/study notes: many helpers are read-modify-write macros that perform multiple register accesses inline, so locking discipline is external; the header mixes state layout, hardware map, and convenience APIs, making it the best starting point for understanding the whole driver’s internal architecture.

## `sources/bpf-next/drivers/media/i2c/adv7511-v4l2.c`
- Purpose: full ADV7511 HDMI transmitter V4L2 subdevice driver with EDID polling/retry logic, HDMI/DVI mode selection, audio setup, CEC support, IRQ handling, pad format negotiation, DV timings programming, and debugfs infoframe inspection.
- Important symbols/configuration: `struct adv7511_state` is large and includes EDID segment cache, delayed-work state, auxiliary I2C clients (EDID/packet memory/CEC), monitor/power flags, media-pad and control state, and CEC bookkeeping. Key flows are `adv7511_probe()`, `adv7511_setup()`, `adv7511_check_monitor_present_status()`, `adv7511_check_edid_status()`, and `adv7511_set_fmt()/s_dv_timings()`.
- Dependencies/integration: depends on external `media/i2c/adv7511.h` platform data/events, V4L2 subdev/audio/pad/control APIs, HDMI infoframe helpers, CEC framework, workqueues, and multiple dummy I2C devices for ADV7511 submaps. It integrates as a sink-only DV encoder entity with optional CEC adapter registration in internal ops.
- Risks/study notes: this is older-style code with minimal locking, lots of direct register traffic, and extensive retry/poll logic; EDID handling is asynchronous and stateful, with power-cycling on CRC/header/read failures; several behaviors hinge on platform data being correct, especially auxiliary I2C addresses and CEC clock.
