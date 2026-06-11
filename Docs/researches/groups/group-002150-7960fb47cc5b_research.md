## `sources/bpf-next/drivers/media/i2c/saa6588.c`
Purpose: V4L2 I2C subdevice driver for the Philips SAA6588 RDS decoder. It polls the chip every 20 ms, converts received RDS blocks into V4L2 block-I/O format, and exposes a small command interface used by radio drivers.

Important symbols/configuration: `struct saa6588` holds the delayed work poller, circular buffer, wait queue, and `sync` state. Module params `debug`, `xtal`, `mmbs`, `plvl`, and `bufblocks` directly shape hardware setup and buffer sizing. `saa6588_configure()` builds the three-byte device config from those params. `saa6588_i2c_poll()` reads 6 bytes minimum, de-duplicates by `last_blocknum`, rewrites status into V4L2 RDS block flags, and enqueues 3-byte blocks. `saa6588_command()` handles private `SAA6588_CMD_*` read/poll/close commands.

Dependencies/integration: Depends on `media/i2c/saa6588.h` for the command ABI and V4L2 RDS block constants, V4L2 subdev core/tuner ops, Linux workqueues, wait queues, and raw I2C transfers. It integrates as an auxiliary decoder behind a radio/tuner driver rather than a standalone character device.

Risks/study notes: `data_available_for_read` is written outside the spinlock in some paths, so synchronization is intentionally loose. Buffer overwrite drops oldest data silently when full. Probe allocates `bufblocks * 3` bytes without validating `bufblocks`, so `0` yields a zero-sized buffer path worth auditing. The file is a useful study example of legacy V4L2 subdev private-command plumbing and low-rate polling-based capture.

## `sources/bpf-next/drivers/media/i2c/saa6752hs.c`
Purpose: Driver for the SAA6752HS MPEG-2 encoder. It configures MPEG transport stream parameters, bitrate/audio mode, aspect ratio, and accepted output frame sizes.

Important symbols/configuration: `struct saa6752hs_state` stores revision, AC-3 capability, MPEG parameters, selected video format, and a V4L2 ctrl handler. `param_defaults` seeds PIDs, aspect, audio encoding, and bitrate defaults. `PAT`, `PMT`, and `PMT_AC3` are MPEG SI templates pushed to the encoder, with CRC recomputed in `saa6752hs_init()`. `saa6752hs_set_bitrate()` programs bitrate/audio registers and derives total mux bitrate. `saa6752hs_s_ctrl()` maps V4L2 MPEG controls into `params`, while `saa6752hs_try_ctrl()` enforces `peak >= nominal` in VBR mode.

Dependencies/integration: Uses V4L2 subdev core/video/pad ops and V4L2 control menus for MPEG controls. Uses `crc32_be()` to finalize PAT/PMT tables. The `.init` subdev op performs the real encoder programming and stream-table upload.

Risks/study notes: Most I2C writes ignore return values, so programming failures are largely silent. `saa6752hs_chip_command()` busy-waits up to 3 seconds for completion but does not validate the initial command write/read. Format handling is PAL-shaped in comments and tables; NTSC support is implied only by `s_std`. Good file to study old-style hardware MPEG encoder setup via V4L2 controls rather than raw ioctl-specific code.

## `sources/bpf-next/drivers/media/i2c/saa7110.c`
Purpose: Legacy driver for the Philips SAA7110(A) analog video decoder. It initializes decoder registers, switches among composite/S-Video inputs, detects analog TV standard, and exposes basic picture controls.

Important symbols/configuration: `struct saa7110` caches 0x35 registers, tracks `norm`, `input`, and stream enable state. `initseq` is the full startup register block. `saa7110_selmux()` selects one of 9 input modes by writing a hard-coded 8-register tuple. `determine_norm()` performs delayed status polling and writes standard-specific registers for NTSC/PAL/SECAM. Control handling is limited to brightness/contrast/saturation/hue via direct register writes.

Dependencies/integration: Uses SMBus byte access, V4L2 subdev video ops (`s_std`, `s_routing`, `s_stream`, `querystd`, `g_input_status`) and a V4L2 ctrl handler. It fits as an analog front-end feeding another capture block.

Risks/study notes: Standard detection uses sleeps on a waitqueue with no wake source, effectively as timed delays. The register cache is only updated on writes, not reads, so it is not authoritative. There is minimal error handling after register programming. This is a compact example of pre-media-controller era decoder drivers centered on hard-coded register recipes.

## `sources/bpf-next/drivers/media/i2c/saa7115.c`
Purpose: Unified driver for multiple Philips/NXP analog decoders and close variants: SAA7111/7111A/7113/7114/7115/7118 and GM7113C/CJC7113-compatible parts. It covers standard selection, routing, scaling, VBI slicing, audio clock generation, control handling, and chip auto-detection.

Important symbols/configuration: `struct saa711x_state` tracks chip model, input/output/radio state, scaler size, audio clock settings, and chroma gain control cluster. `saa711x_has_reg()` gates register access by chip variant. Large init/config tables (`saa7111_init`, `saa7113_init`, `gm7113c_init`, `saa7115_cfg_*`) encode per-model startup and 50/60 Hz scaler/VBI modes. `saa711x_set_size()` computes scaler parameters and writes task-B output/scaling registers. `saa711x_set_v4lstd()` switches standard-specific timing and audio clocking. `saa711x_set_lcr()`, `saa711x_decode_vbi_line()`, `saa711x_decode_vps()`, and `saa711x_decode_wss()` implement sliced/raw VBI control and decode paths. `saa711x_detect_chip()` fingerprints chips via repeated reads of register 0.

Dependencies/integration: Strongly tied to `saa711x_regs.h` symbolic register map and `media/i2c/saa7115.h` platform data/flags. Uses V4L2 core/video/tuner/audio/vbi/pad ops, optional media-controller pads, V4L2 controls, and debug register access. This is the main analog-decoder stack piece in this subset.

Risks/study notes: Behavior is heavily table-driven and variant-sensitive; wrong model detection would program invalid registers. Several comments explicitly note illegal/non-datasheet values kept for compatibility. VBI support for some variants is marked experimental. Study this file together with `saa711x_regs.h`; most logic is manipulating a shared register architecture across chip families.

## `sources/bpf-next/drivers/media/i2c/saa711x_regs.h`
Purpose: Central register and bitfield header for the SAA711x family. It gives symbolic names for decoder, audio clock, VBI slicer, scaler, and PLL registers plus a few SAA7113-specific masks.

Important symbols/configuration: Register defines cover the whole address space used by `saa7115.c`, from frontend decoder registers (`R_02_INPUT_CNTL_1`) through scaler tasks A/B (`R_90_*`, `R_C0_*`) and PLL/pulse generator (`R_F0_*`). The SAA7113 mask/offset macros (`SAA7113_R_08_*`, `SAA7113_R_10_*`, `SAA7113_R_12_*`, `SAA7113_R_13_*`) support platform-data overrides. The large `#if 0` block is documentation/debug scaffolding, not compiled code.

Dependencies/integration: Consumed almost entirely by `saa7115.c`; the naming scheme makes the driver’s register tables and scaler code readable.

Risks/study notes: This header is ABI-relevant only inside the driver source tree, but it is the canonical mapping for magic register numbers in the family. The disabled descriptor table is useful as human reference when auditing register writes.

## `sources/bpf-next/drivers/media/i2c/saa7127.c`
Purpose: V4L2 subdevice driver for Philips SAA7127/SAA7129 video encoders, including output selection, standard programming, internal test-pattern selection, and VBI insertion for VPS/WSS/closed captions/XDS.

Important symbols/configuration: `struct saa7127_state` tracks output/input type, standard, enable flags, cached VBI payloads, and key register shadows `reg_2d`, `reg_3a`, `reg_61`. Init tables are split into common, 60 Hz, 50 Hz PAL, 50 Hz SECAM, and SAA7129 extra programming. `saa7127_set_std()` selects timing/subcarrier tables. `saa7127_set_output_type()` maps logical output modes to register 0x2d/0x3a. `saa7127_set_cc()`, `saa7127_set_xds()`, `saa7127_set_wss()`, and `saa7127_set_vps()` encode VBI services into fixed line/register locations.

Dependencies/integration: Uses `media/i2c/saa7127.h` enums for input/output routing, V4L2 video and VBI subdev ops, and optional ADV_DEBUG register access. It is the encoder-side counterpart to the analog decoders.

Risks/study notes: Detection is heuristic: register 0 must match reserved-bit expectations and register `0x29` must read `0x1d`; SAA7129 detection mutates register `0x4f`. Write retries exist, but most higher-level flows ignore return codes. This file is a good example of legacy encoder drivers that inject analog-TV ancillary services entirely in software.

## `sources/bpf-next/drivers/media/i2c/saa717x.c`
Purpose: Reverse-engineered driver for SAA717x family audio/video decoders, with NTSC-focused scaler/video setup and unusually extensive audio-path programming.

Important symbols/configuration: `struct saa717x_state` carries both video routing state and many audio mixer/tuner fields. `saa717x_write()`/`saa717x_read()` implement 16-bit addressed register access with special handling for 3-byte “firmware/long” registers. `reg_init_initialize` is a huge raw register script establishing decoder, scaler, gamma, audio, and mux state. `set_audio_mode()` and `set_audio_regs()` manage audio routing/volume/bass/treble using registers `0x46c`, `0x470`, `0x480`, `0x488`, etc. `set_h_prescale()`, `set_v_scale()`, and `saa717x_set_fmt()` program task A/B scaling. `get_inf_dev_status()` decodes audio-standard/status bits from register `0x528`.

Dependencies/integration: Uses V4L2 subdev core/tuner/audio/video/pad ops and a V4L2 ctrl handler for picture plus audio controls. No external register header is used; all addresses are embedded.

Risks/study notes: Comments explicitly say the driver is reverse engineered and “currently only working for NTSC.” Large init tables contain many unknown-purpose writes and repeated sequences, so maintenance risk is high. `saa717x_write()` returns boolean success rather than standard negative errno, which weakens error reporting consistency. Best studied as a forensic/bring-up driver rather than a polished reference design.

## `sources/bpf-next/drivers/media/i2c/saa7185.c`
Purpose: Driver for the Philips SAA7185B video encoder. It initializes PAL/NTSC encoder state, switches between two external input sources or internal color bars, and powers down output on remove.

Important symbols/configuration: `struct saa7185` caches 128 register values and current norm. `init_common`, `init_pal`, and `init_ntsc` are block-programmed setup tables. `saa7185_write_block()` exploits auto-increment raw I2C when available, otherwise falls back to byte writes. `saa7185_s_routing()` switches among SAA7111 input, ZR36060 input, and color bars by updating registers `0x3a`, `0x61`, and `0x6e`.

Dependencies/integration: Uses V4L2 core/video subdev ops and simple SMBus/I2C access. The comments indicate pairing with decoder chips such as SAA7111 or Zoran hardware.

Risks/study notes: The comment inside `saa7185_write_block()` refers to “adv7175”, suggesting copy/paste ancestry. There is no capability or control framework beyond routing and norm. This is a small, table-driven encoder driver whose main value is documenting register presets and input mux behavior.

## `sources/bpf-next/drivers/media/i2c/sony-btf-mpx.c`
Purpose: Audio multiplex (MPX) companion driver for Sony BTF tuner modules. It configures TV audio demod/matrix settings for mono, A2, NICAM, bilingual modes, and region-specific standards.

Important symbols/configuration: `struct sony_btf_mpx` stores selected MPX preset index and requested V4L2 tuner audio mode. `mpx_audio_modes[]` is the core table: each entry describes register values for modus, source, prescalers, system, and volume for a regional audio standard. `mpx_setup()` resets the MPX block, derives the correct `SOURCE` field from requested audmode, then writes the full register sequence using `mpx_write()`. `sony_btf_mpx_s_std()` maps V4L2 video standard to a default MPX mode base index.

Dependencies/integration: Pure V4L2 subdev tuner/video ops; it relies on the surrounding tuner stack to call `s_std` and `s_tuner`. Uses raw `i2c_transfer()` with a 5-byte command format rather than SMBus helpers.

Risks/study notes: `force_mpx_mode` is declared as a module parameter but never used in visible code. The mode table is hardware-specific to the BTF-PG472Z comments and assumes detailed register semantics that are not abstracted elsewhere. Good study target for how analog audio standard selection was historically bolted onto tuner subsystems.

## `sources/bpf-next/drivers/media/i2c/st-mipid02.c`
Purpose: Modern V4L2 bridge driver for the ST MIPID02 CSI-2 to parallel converter. It parses DT endpoints, powers the bridge with regulators/clock/reset GPIO, configures CSI lane/polarity/timing, and forwards streams from an async-bound upstream sensor.

Important symbols/configuration: `struct mipid02_dev` holds endpoint descriptions, async notifier state, remote subdevice linkage, runtime-PM resources, and a small register shadow block `r`. Format helpers `bpp_from_code()`, `data_type_from_code()`, `serial_to_parallel_code()`, and `get_fmt_code()` normalize supported CSI codes and parallel output codes. `mipid02_configure_from_rx()` derives lane enable/polarity/swap configuration and calls `mipid02_configure_from_rx_speed()`, which computes `clk_lane_reg1` timing from upstream link frequency via `v4l2_get_link_freq()`. `mipid02_enable_streams()` builds and writes the full bridge register set, then enables the upstream source stream; `disable_streams()` reverses that. `mipid02_parse_rx_ep()` and `mipid02_parse_tx_ep()` read DT graph endpoints and register async matching.

Dependencies/integration: Strongly depends on CCI/regmap helpers, V4L2 async notifier/subdev state, fwnode endpoint parsing, runtime PM, regulators, and DT graph bindings. It sits between a MIPI sensor and a downstream parallel receiver in the media graph.

Risks/study notes: Only sink pad 0 is supported; sink 1 exists structurally but is rejected. Link-frequency retrieval is mandatory and failure is fatal. Lane mapping support is constrained: clock lane must be physical lane 0 and only limited data-lane swapping is handled. This file is a good reference for modern bridge-driver patterns: active-state formats, async graph binding, and stream-enabled pad ops.

## `sources/bpf-next/drivers/media/i2c/t4ka3.c`
Purpose: Modern V4L2 sensor driver for the Toshiba T4KA3 8 MP CSI-2 camera. It supports crop/format negotiation, 1x/2x binning-derived modes, basic image controls, runtime PM, and stream setup via CCI regmap.

Important symbols/configuration: Geometry constants define native/active array sizes, timing, and fixed pixel rate/link frequency assumptions. `struct t4ka3_data` holds the subdev, single source pad, controls, current mode window/binning, GPIOs, regmap, and lane info. `t4ka3_init_config`, `t4ka3_pre_mode_set_regs`, and `t4ka3_post_mode_set_regs` are the startup/mode scripts. `t4ka3_calc_mode()` chooses binning and centered post-binning window placement from active crop + requested format. `t4ka3_set_pad_format()` updates active mode bookkeeping and dynamically adjusts `vblank`/`hblank` control ranges. `t4ka3_enable_stream()` powers up, writes init scripts, enables param hold, applies mode registers, restores controls, releases hold, and starts streaming.

Dependencies/integration: Uses CCI regmap, V4L2 async sensor registration, subdev active-state crop/format APIs, runtime PM, GPIO-based powerdown/reset, ACPI matching, and V4L2 control framework. It is a single-source-pad RAW10 Bayer CSI-2 sensor.

Risks/study notes: Several comments note missing datasheet knowledge and inferred behavior: pixel rate/link frequency are approximations, some registers are “unknown”, and output height is written as `fmt->height - 2` due to observed hardware behavior. `T4KA3_REG_DIGGAIN_*` are defined but unused, so only analogue gain is currently exposed. The new copyright line shows 2026 maintenance activity, but the driver still carries reverse-engineering-style caveats; study it as a pragmatic sensor driver built from observed behavior rather than complete vendor documentation.
