## `sources/bpf-next/include/media/frame_vector.h`
Purpose: typed wrapper around a flexible array of pinned frames used by `frame_vector.c`, abstracting whether entries are `struct page *` or PFNs. Key API is `get_vaddr_frames()` / `put_vaddr_frames()` plus lazy converters `frame_vector_pages()` and `frame_vector_pfns()`, with `got_ref` and `is_pfns` tracking ownership/representation.  
Dependencies/integration: relies on core MM types like `struct page` and kernel error-pointer conventions (`ERR_PTR`). Risk/study note: callers must respect the representation switch and handle `ERR_PTR()` from `frame_vector_pages()`; `void *ptrs[]` makes type safety entirely API-driven.

## `sources/bpf-next/include/media/i2c/adp1653.h`
Purpose: public driver interface for the ADP1653 flash LED controller, mostly register/bit definitions plus platform and runtime state structs. Important symbols include register constants, intensity/timeout conversion macros, `struct adp1653_platform_data`, and `struct adp1653_flash` embedding V4L2 subdev/control state.  
Dependencies/integration: tied to I2C, GPIO descriptors, V4L2 controls, and subdev infrastructure. Risk/study note: intensity macros encode hardware quantization and base offsets, so off-by-one/range-clamp mistakes in drivers or board data would directly misprogram current limits.

## `sources/bpf-next/include/media/i2c/adv7183.h`
Purpose: tiny binding header defining ADV7183 input and output selector constants. It exposes only enumerated numeric IDs for composite, S-Video, component inputs, and 8/16-bit output selection.  
Dependencies/integration: intended for board or driver routing configuration with no runtime structs. Risk/study note: values are ABI-like magic numbers; wrong selection maps to the wrong analog pins.

## `sources/bpf-next/include/media/i2c/adv7343.h`
Purpose: platform-data contract for ADV7343 video encoder configuration. Important symbols are output IDs and nested structs `adv7343_power_mode`, `adv7343_sd_config`, and `adv7343_platform_data` describing DAC power and SD output routing.  
Dependencies/integration: plain C types, meant for board files or platform registration. Risk/study note: comments map fields to datasheet registers, so this header is effectively part of the hardware programming spec.

## `sources/bpf-next/include/media/i2c/adv7393.h`
Purpose: minimal ADV7393 header exposing output IDs. It serves as a shared symbolic namespace for composite/component/S-Video output selection.  
Dependencies/integration: no structs or helper APIs. Risk/study note: very thin interface means most device behavior lives elsewhere; this file mainly preserves consistent numeric IDs.

## `sources/bpf-next/include/media/i2c/adv7511.h`
Purpose: shared definitions for the ADV7511 HDMI transmitter, especially async event payloads and platform I2C addressing. Important symbols are notify event IDs, `adv7511_monitor_detect`, `adv7511_edid_detect`, and `adv7511_platform_data`.  
Dependencies/integration: meant for notifier-style communication between subdev and parent plus board-provided auxiliary I2C addresses. Risk/study note: event payload layout is part of internal cross-driver API, so field meaning must stay stable.

## `sources/bpf-next/include/media/i2c/adv7604.h`
Purpose: substantial configuration header for ADV7604/ADV76xx decoders, defining enums for analog muxing, bus reorder, color space, output mode, page map, pads, and platform data. `struct adv76xx_platform_data` carries many bitfield-backed boot-time hardware options, I2C sub-addresses, and free-run behavior.  
Dependencies/integration: depends on V4L2 control IDs and Linux integer types; used by decoder drivers and possibly board code. Risk/study note: many fields correspond directly to register bits, so invalid combinations or stale defaults can silently misconfigure signal polarity, bus order, or page addressing.

## `sources/bpf-next/include/media/i2c/adv7842.h`
Purpose: richer ADV7842 configuration header covering muxing, bus order, mode, video standard selection, drive strength, SDP CSC/sync tuning, EDID port IDs, and a RAM-test ioctl. `struct adv7842_platform_data` is the key integration object and exposes fine-grained register-level boot settings.  
Dependencies/integration: uses V4L2 custom control IDs and kernel ioctl macros; board code can provide I2C page addresses and SDRAM/deinterlacer settings. Risk/study note: the header mixes stable selectors with low-level register programming knobs, so compatibility depends on matching silicon expectations exactly.

## `sources/bpf-next/include/media/i2c/ak881x.h`
Purpose: defines interface mode and component/field flag bits for AK8813/AK8814 encoders plus a tiny `ak881x_pdata` wrapper. It is essentially a flag namespace.  
Dependencies/integration: no external media types here; consumers interpret `flags` bitwise. Risk/study note: compact flag-only API makes miscombination easy if callers do not mask with `AK881X_IF_MODE_MASK`.

## `sources/bpf-next/include/media/i2c/bt819.h`
Purpose: internal kernel-only ioctl definitions for BT819 FIFO reset notifications. The two `_IO` values differentiate low/high reset signaling when inputs or standards change.  
Dependencies/integration: consumed by kernel drivers only, not userspace. Risk/study note: despite ioctl form, comments explicitly mark these as internal and that distinction matters for compatibility expectations.

## `sources/bpf-next/include/media/i2c/cs5345.h`
Purpose: defines CS5345 input selector IDs and master-clock ratio constants. No structs or helpers are provided.  
Dependencies/integration: intended for input routing/configuration in the corresponding audio driver. Risk/study note: clock ratio constants are literal register encodings, not abstract multipliers.

## `sources/bpf-next/include/media/i2c/cs53l32a.h`
Purpose: names the three logical input choices for the CS53L32A audio chip. The comments explain why there are three software inputs despite two physical inputs.  
Dependencies/integration: simple symbolic API for routing code. Risk/study note: semantic distinction between `IN1` and `IN2` is mode-based, not physical-port-based.

## `sources/bpf-next/include/media/i2c/ds90ub9xx.h`
Purpose: platform-data definition for DS90UB9xx FPD-Link serializers. `struct ds90ub9xx_platform_data` carries deserializer port index, an `i2c_atr` bridge pointer, and back-channel rate.  
Dependencies/integration: depends on forward declaration of `struct i2c_atr`; this is a bridge/board integration header. Risk/study note: the ATR pointer implies external lifecycle/ownership constraints not described here.

## `sources/bpf-next/include/media/i2c/ir-kbd-i2c.h`
Purpose: shared state and initialization contract for I2C IR keyboard/remotes. Important symbols are `struct IR_i2c`, callback signature `get_key`, `enum ir_kbd_get_key_fn`, and `struct IR_i2c_init_data`.  
Dependencies/integration: depends on `rc-core`, I2C clients, delayed work, and mutexes; supports both receive polling and transmit settings. Risk/study note: locking comment makes TX/RX exclusion explicit, and the API allows either direct function pointers or baked-in decoder selections.

## `sources/bpf-next/include/media/i2c/lm3560.h`
Purpose: platform and conversion definitions for LM3560/LM3559 flash LEDs. Key content is current/timeout conversion macros, LED IDs, peak-current enum, and `struct lm3560_platform_data`.  
Dependencies/integration: references V4L2 subdev headers but primarily exposes board constraints. Risk/study note: conversion macros clamp below-minimum to zero-register behavior, so callers need to understand whether zero means disabled or minimum hardware setting.

## `sources/bpf-next/include/media/i2c/lm3646.h`
Purpose: platform-data and register-value conversion helpers for LM3646 flash LED control. It defines total and per-LED current/timeout quantization and `struct lm3646_platform_data`.  
Dependencies/integration: similar role to `lm3560.h`, with V4L2 subdev include for media-side usage. Risk/study note: some conversions use `<=` and add `+1`, reflecting nonzero register encoding; that asymmetry is easy to misuse.

## `sources/bpf-next/include/media/i2c/m52790.h`
Purpose: defines bitfields for a Mitsubishi A/V routing switch. It covers two input switch blocks, two output/audio blocks, and aggregate convenience macros like `M52790_IN_V2` and `M52790_OUT_AMP_STEREO`.  
Dependencies/integration: pure macro interface for driver register composition. Risk/study note: SW1/SW2 fields occupy different bit regions inside one combined value, so callers must compose carefully.

## `sources/bpf-next/include/media/i2c/mt9t112.h`
Purpose: platform-data interface for MT9T112 camera PLL and bus flags. The main pieces are `struct mt9t112_pll_divider`, `MT9T112_FLAG_PCLK_RISING_EDGE`, and `struct mt9t112_platform_data`.  
Dependencies/integration: intended for sensor driver setup from board data. Risk/study note: divider fields are opaque register-oriented values; correctness depends on external clock-tree calculations not present here.

## `sources/bpf-next/include/media/i2c/mt9v011.h`
Purpose: minimal board-data definition for the MT9V011 sensor, exposing only crystal frequency. It keeps the sensor/board contract very small.  
Dependencies/integration: plain scalar config. Risk/study note: `xtal` is in Hz, so unit mismatches are the main hazard.

## `sources/bpf-next/include/media/i2c/ov2659.h`
Purpose: board-data interface for OV2659 with a single `link_frequency` field. It encodes desired pixel/link clocking in platform data.  
Dependencies/integration: plain sensor config consumed by the driver. Risk/study note: `s64` suggests negative error-style values are possible elsewhere, but this struct itself expects a real frequency.

## `sources/bpf-next/include/media/i2c/ov7670.h`
Purpose: static configuration for OV7670 camera bring-up. Important fields in `struct ov7670_config` constrain minimum output size, external clock, SMBus vs I2C access, PLL bypass, and horizontal-blanking pixel-clock behavior.  
Dependencies/integration: board/platform code fills this and the driver consumes it. Risk/study note: several booleans affect low-level transport/timing, so incompatible settings can break communication rather than image quality.

## `sources/bpf-next/include/media/i2c/ov772x.h`
Purpose: OV772x sensor configuration header with image flip flags and an edge-control mini-DSL. Key symbols are `OV772X_FLAG_*`, `struct ov772x_edge_ctrl`, the manual/auto edge macros, and `struct ov772x_camera_info`.  
Dependencies/integration: used by board or machine code to preset sensor behavior. Risk/study note: `OV772X_MANUAL_EDGE_CTRL` lives in an otherwise unused strength bit, so raw strength values must be masked correctly.

## `sources/bpf-next/include/media/i2c/rj54n1cb0c.h`
Purpose: small private-data header for the RJ54N1CB0C sensor, exposing master clock frequency and an `ioctl_high` behavior flag.  
Dependencies/integration: plain board data. Risk/study note: `ioctl_high` is semantically opaque here; the consumer driver must be read to know its hardware effect.

## `sources/bpf-next/include/media/i2c/saa6588.h`
Purpose: internal interface for the SAA6588 RDS decoder. `struct saa6588_command` bundles read/poll state including userspace buffer and file/poll context, and the header defines kernel-only ioctl commands.  
Dependencies/integration: uses userspace pointer annotations, poll types, and file structs. Risk/study note: this is tightly coupled to kernel file-ops behavior and is not a public userspace ABI despite ioctl-like symbols.

## `sources/bpf-next/include/media/i2c/saa7115.h`
Purpose: mixed configuration header for SAA7111/3/4/5 decoders, including input/output IDs, crystal frequencies, audio clock flags, SAA7113 register-setting enums, and optional platform overrides. `struct saa7115_platform_data` is unusual in that many members are pointers, allowing “optional override” semantics.  
Dependencies/integration: used by board code and decoder driver; some values map directly to init tables and registers. Risk/study note: pointer-valued overrides require valid storage lifetime, and comments document subtle defaults that callers must preserve intentionally.

## `sources/bpf-next/include/media/i2c/saa7127.h`
Purpose: simple enum namespace for SAA7126/7/8/9 input mode and output signal type selection. It standardizes test-image versus normal input and several analog output combinations.  
Dependencies/integration: intended for encoder routing/configuration. Risk/study note: no validation helpers are present, so unsupported combinations must be rejected elsewhere.

## `sources/bpf-next/include/media/i2c/tc358743.h`
Purpose: platform-data and custom-control definitions for the TC358743 HDMI-to-CSI-2 bridge. `struct tc358743_platform_data` carries debounce delays, HDCP toggle, FIFO level, PLL factors, detailed CSI timing registers, and PHY auto-reset behaviors.  
Dependencies/integration: tied to V4L2 control IDs and HDMI/CSI hardware tuning. Risk/study note: many fields are direct register programming values derived from vendor spreadsheets/specs, so portability and correctness depend on careful board-specific calculation.

## `sources/bpf-next/include/media/i2c/tda1997x.h`
Purpose: platform-data contract for the TDA1997x HDMI receiver’s video/audio output formatting. The struct exposes bus type/width, port pin config, polarity and delay tuning, sync selection, and audio port parameters.  
Dependencies/integration: depends on `enum v4l2_mbus_type`; otherwise board-facing. Risk/study note: array sizes and raw integer fields indicate low abstraction, so invalid bus or audio combinations are possible if not checked in the driver.

## `sources/bpf-next/include/media/i2c/ths7303.h`
Purpose: very small platform-data header for THS7303 channel bias values. It exposes only three per-channel `u8` settings.  
Dependencies/integration: board-level analog filter/amplifier tuning. Risk/study note: no units or ranges are described here, so the driver/datasheet must define valid bias encodings.

## `sources/bpf-next/include/media/i2c/tvaudio.h`
Purpose: internal address list and input IDs for `tvaudio.c`. It defines several legacy chip I2C addresses and `tvaudio_addrs()` returns a probe table terminated by `I2C_CLIENT_END`.  
Dependencies/integration: relies on I2C probing conventions. Risk/study note: the header duplicates several address defines verbatim; harmless here, but it signals legacy maintenance style.

## `sources/bpf-next/include/media/i2c/tvp514x.h`
Purpose: shared constants and platform data for the TVP514x decoder. It includes input/output enums, frame geometry constants, module name/XCLK defaults, and `struct tvp514x_platform_data` for sync polarity selection.  
Dependencies/integration: board routing and decoder initialization. Risk/study note: enum values encode register selections directly, and `OUTPUT_20BIT_422_SEPERATE_SYNC` preserves a spelling typo that consumers must match.

## `sources/bpf-next/include/media/i2c/tvp7002.h`
Purpose: platform configuration for the TVP7002 video digitizer. `struct tvp7002_config` carries clock, sync, field-ID, and sync-on-green polarity decisions.  
Dependencies/integration: board/driver integration header with no helpers. Risk/study note: all fields are booleans mapping to hardware polarity; wrong defaults invert signaling rather than fail loudly.

## `sources/bpf-next/include/media/i2c/tw9910.h`
Purpose: exposes TW9910 MPOUT function selection and bus-width configuration. `enum tw9910_mpout_pin` defines the alternate signal on the multipurpose output, and `struct tw9910_video_info` pairs it with 8/16-bit bus width.  
Dependencies/integration: sensor/decoder board data. Risk/study note: `buswidth` is an `unsigned long` instead of an enum, so callers can pass nonsensical values unless validated elsewhere.

## `sources/bpf-next/include/media/i2c/uda1342.h`
Purpose: names the two UDA1342 inputs. It is a minimal symbolic header.  
Dependencies/integration: used by audio routing code. Risk/study note: IDs start at 1 rather than 0, which matters if code assumes zero-based inputs.

## `sources/bpf-next/include/media/i2c/upd64031a.h`
Purpose: defines mode bits for the NEC ghost-reduction chip. It covers ghost reduction state, 3DYCS routing, and external composite/vertical sync selection.  
Dependencies/integration: pure bitfield composition for companion video-processing drivers. Risk/study note: mode constants mix plain values and shifted flags, so callers likely OR them into a single register word.

## `sources/bpf-next/include/media/i2c/upd64083.h`
Purpose: defines mode and input-source bits for the NEC 3D Y/C separator. Comments explain the functional meaning of YCS/YCNR/MNNR modes and when external Y-ADC should be selected.  
Dependencies/integration: routing/config header for video front-end stacks that may pair with `upd64031a`. Risk/study note: external Y-ADC is incompatible with some modes, and that constraint exists only in comments here.

## `sources/bpf-next/include/media/i2c/wm8775.h`
Purpose: input bitmask definitions and a tiny platform-data struct for WM8775 audio. Inputs are combinable bit flags, reflecting hardware multiplexing, and `wm8775_platform_data` carries a legacy `is_nova_s` quirk.  
Dependencies/integration: driver uses this for routing and special-case behavior. Risk/study note: the FIXME in the struct documents technical debt and signals that the platform-data shape is not ideal.

## `sources/bpf-next/include/media/imx.h`
Purpose: compatibility wrapper that re-exports `<linux/imx-media.h>` under the media include namespace. It contains no local declarations.  
Dependencies/integration: purely an include indirection. Risk/study note: study should focus on the underlying Linux header, not this wrapper.

## `sources/bpf-next/include/media/ipu-bridge.h`
Purpose: ACPI/software-node bridge API for Intel IPU camera sensor discovery and instantiation. It defines software-node construction macros, SSDB buffer layout, property/name helper structs, sensor/runtime state (`ipu_sensor`, `ipu_bridge`), and feature-gated helper APIs such as `ipu_bridge_init()`.  
Dependencies/integration: deeply tied to ACPI IDs, software nodes, V4L2 fwnode orientation, and optional IVSC/VCM topology. Risk/study note: this header encodes binary layout (`__packed` SSDB) and generated property-name buffers, so structure fidelity and string sizing are critical.

## `sources/bpf-next/include/media/ipu6-pci-table.h`
Purpose: central PCI ID table for Intel IPU6 variants. It declares symbolic device IDs and a `static const struct pci_device_id ipu6_pci_tbl[]` ready for driver matching.  
Dependencies/integration: plugs directly into PCI probe tables. Risk/study note: being a header-defined static table allows reuse but duplicates object data into each includer.

## `sources/bpf-next/include/media/jpeg.h`
Purpose: symbolic constants for common JPEG marker bytes. It covers SOI/EOI, SOF0, DHT, SOS, DQT, APP0, COM, and related markers.  
Dependencies/integration: useful to parsers or codec helpers dealing with JPEG bitstreams. Risk/study note: it is intentionally incomplete; only markers needed by in-tree users appear here.

## `sources/bpf-next/include/media/media-dev-allocator.h`
Purpose: optional allocator API for shared `media_device` instances on USB media-controller systems. Under `CONFIG_MEDIA_CONTROLLER && CONFIG_USB`, it exposes refcounted allocate/delete helpers; otherwise it compiles to inert stubs.  
Dependencies/integration: bridges USB devices and media controller lifetime management. Risk/study note: the config-gated stub returning `NULL` means callers must already tolerate “feature absent” behavior.

## `sources/bpf-next/include/media/media-device.h`
Purpose: core media-controller device definition and registration API. Major content includes `struct media_device`, `media_device_ops`, entity-notify support, registration/unregistration helpers, iteration macros, bus-specific init helpers, and config-disabled stubs.  
Dependencies/integration: central integration point tying entities, links, interfaces, devnodes, requests, graph locking, and debugfs together. Risk/study note: lifetime/locking contracts are heavily documented here; many APIs require prior initialization and/or `graph_mutex` discipline.

## `sources/bpf-next/include/media/media-devnode.h`
Purpose: kernel-side media character-device abstraction. `struct media_file_operations` mirrors file ops, `struct media_devnode` couples cdev/device state with a media device, and helper APIs manage register/unregister flow and registration-state checks.  
Dependencies/integration: used by media core and device-node interfaces to expose media entities/interfaces to userspace. Risk/study note: unregister is explicitly two-phase (`_prepare` then `_unregister`) to close open-vs-remove races.

## `sources/bpf-next/include/media/media-entity.h`
Purpose: the main media-graph model: graph object IDs, entities, pads, links, interfaces, pipelines, iterators, and all helper APIs to build/traverse/configure graphs. Important structures include `media_gobj`, `media_entity`, `media_pad`, `media_link`, `media_pipeline`, and `media_entity_operations`.  
Dependencies/integration: this is foundational to the media-controller subsystem and interacts with `media_device`, V4L2 subdev/video-device embedding, fwnodes, and userspace graph ABI flags. Risk/study note: many helpers assume correct registration order and locking; object IDs pack type bits into IDs, and several APIs are deprecated but still exposed for compatibility.

## `sources/bpf-next/include/media/media-request.h`
Purpose: media request API for batching stateful operations across buffers and controls. It defines request state machine enums, `struct media_request`, request-object ops/state, locking helpers for access/update, bind/unbind/complete flows, and config-dependent stubs.  
Dependencies/integration: sits atop `media_device`, krefs, spinlocks, wait queues, and per-driver request object types. Risk/study note: request correctness depends on state transitions and completion accounting (`num_incomplete_objects`, manual completion), so double-complete or forgotten unbinds can stall requests indefinitely.

## `sources/bpf-next/include/media/mipi-csi2.h`
Purpose: canonical MIPI CSI-2 data-type constants for short and long packets. It exposes generator-style macros for generic and user-defined packet types.  
Dependencies/integration: shared by drivers parsing or generating CSI-2 streams. Risk/study note: macro arguments are only comment-ranged, not validated.

## `sources/bpf-next/include/media/rc-core.h`
Purpose: core remote-control subsystem API and device model. It defines RC driver modes, scancode filters, LIRC file-handle state, the large `struct rc_dev`, registration APIs, raw IR event ingestion/encoding helpers, and small inline utilities like NEC byte-to-scancode conversion.  
Dependencies/integration: spans input subsystem, timers, FIFOs, LIRC, raw decoders/encoders, and device-model registration. Risk/study note: `rc_dev` is stateful and callback-heavy; protocol bitmasks, wakeup filtering, and timer-driven key lifecycle mean concurrency and state consistency are central.

## `sources/bpf-next/include/media/rc-map.h`
Purpose: protocol-bit definitions, scancode construction macros, keymap data structures, map registration APIs, and a long list of in-kernel keymap names. `struct rc_map` and `struct rc_map_table` are the primary data contracts.  
Dependencies/integration: consumed by RC drivers and the RC core, with feature-dependent protocol bit composition via Kconfig. Risk/study note: protocol bit availability varies at build time, so “all decoder/encoder” masks are configuration-sensitive rather than absolute.

## `sources/bpf-next/include/media/rcar-fcp.h`
Purpose: optional API for Renesas R-Car FCP device acquisition/control. When enabled it exposes get/put/device/enable/disable/reset calls; otherwise it returns benign stubs or `ERR_PTR(-ENOENT)`.  
Dependencies/integration: bridge between video drivers and the separate FCP block driver. Risk/study note: mixed stub behavior (`0`, `NULL`, or `ERR_PTR`) means callers must understand which functions require explicit error handling.

## `sources/bpf-next/include/media/tpg/v4l2-tpg.h`
Purpose: extensive API for the V4L2 test-pattern generator used by drivers and tests. It defines color/pattern/aspect/motion enums, exported color tables, the large mutable `struct tpg_data`, allocation/init/fill APIs, and many inline setters that lazily mark recalculation flags.  
Dependencies/integration: depends on V4L2 pixel/color metadata, memory allocation, and drivers using synthetic frame generation. Risk/study note: this is effectively a state machine; many setters only flip `recalc_*` flags, so correctness depends on later regeneration paths honoring those flags.

## `sources/bpf-next/include/media/tuner-types.h`
Purpose: data-driven description of analog/digital tuner capabilities. It defines parameter/tuner structs (`tuner_range`, `tuner_params`, `tunertype`), many detailed per-tuner electrical/tda9887 behavior flags, and exported `tuners[]` metadata.  
Dependencies/integration: used by legacy/simple tuner drivers to convert frequency requests into control bytes and IF behavior. Risk/study note: numerous bitfields encode analog-domain quirks; comments are part of the spec and necessary to interpret otherwise opaque flags.

## `sources/bpf-next/include/media/tuner.h`
Purpose: legacy tuner identifier namespace and setup contract. It contains many `TUNER_*` numeric IDs, TDA9887-related config flags/macros, `enum tuner_mode`, and `struct tuner_setup` for broadcasting tuner configuration to multiple devices.  
Dependencies/integration: kernel-only header tied to V4L2 tuner modes and media-controller support. Risk/study note: large flat ID space is effectively ABI within the media stack, and comments show the API evolved to support multiple tuner devices with mode masking.

## `sources/bpf-next/include/media/tveeprom.h`
Purpose: parser interface for Hauppauge TV EEPROM contents. `struct tveeprom` captures parsed capabilities/IDs/MAC info, and the two functions read raw EEPROM data and decode Hauppauge analog layouts.  
Dependencies/integration: uses Ethernet address sizing and I2C clients; consumed by bridge drivers needing board autodetection. Risk/study note: the header lacks a conventional include guard in the provided excerpt, which is unusual and worth verifying in surrounding include structure.

## `sources/bpf-next/include/media/v4l2-async.h`
Purpose: asynchronous V4L2 subdevice matching/registration API. It defines match descriptors, async connection/notifier structures, notifier callbacks, helper allocators for fwnode/I2C matches, endpoint list support, and register/unregister/cleanup functions.  
Dependencies/integration: central to bridge-sensor discovery via fwnodes or legacy I2C topology, and interacts with `v4l2_device`/`v4l2_subdev`. Risk/study note: driver-specific async structs must embed `v4l2_async_connection` first, making layout a hard contract.

## `sources/bpf-next/include/media/v4l2-cci.h`
Purpose: typed helpers for MIPI CCI register access on top of regmap. It defines width/address encoding macros (`CCI_REG8/16/...`, endianness flag), `struct cci_reg_sequence`, read/write/update/multi-write APIs, and an optional I2C regmap initializer.  
Dependencies/integration: bridges camera sensor drivers, regmap, and I2C. Risk/study note: register width is encoded into the register constant itself, so callers must consistently use the macros; mixing raw addresses with CCI helpers would be incorrect.

## `sources/bpf-next/include/media/v4l2-common.h`
Purpose: broad collection of internal V4L2 helper APIs and compatibility glue. It includes logging macros for I2C/V4L2 devices, control-query filling, I2C/SPI subdev helper APIs, legacy private ioctls, image/frame-size helpers, pixel-format metadata helpers, link-frequency utilities, sensor clock helpers, and colorspace validation inlines.  
Dependencies/integration: spans V4L2 core, I2C/SPI, clocks, media controller, and userspace-facing format structs. Risk/study note: this header mixes modern helpers with explicitly deprecated/internal interfaces, so new code should distinguish “supported utility” from “legacy compatibility baggage.”
