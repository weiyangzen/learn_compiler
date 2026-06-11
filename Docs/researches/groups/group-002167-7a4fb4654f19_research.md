## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-cards.c`
Purpose: board database plus small V4L2-facing helpers. Most of the file is static `struct ivtv_card` data describing supported CX23415/CX23416 boards: capabilities, input routing, GPIO behavior, tuner choices, PCI ID matches, and I2C probe address sets.

Important symbols/configuration:
- `ivtv_i2c_std`, `ivtv_i2c_radio`, `ivtv_i2c_tda8290`: canned tuner/demod/radio probe address lists.
- Per-board `ivtv_card_*` entries define `hw_*` bitmasks, `video_inputs`, `audio_inputs`, `radio_input`, GPIO tables, tuner fallbacks, optional `xceive_pin`, and `pci_list`.
- `ivtv_card_list[]` is the driver’s canonical card index table; variant cards with shared PCI IDs are intentionally last.
- Helpers `ivtv_get_card`, `ivtv_get_input`, `ivtv_get_output`, `ivtv_get_audio_input`, `ivtv_get_audio_output` translate card tables into V4L2 objects.

Dependencies/integration:
- Depends on `ivtv-cards.h` structs/constants, `ivtv-driver.h` for `struct ivtv`, and external media chip headers for mux/audio/video input constants.
- Used by probe-time autodetection in `ivtv-driver.c`, by GPIO/I2C registration paths, and by ioctl/file-op code exposing enumerated inputs/outputs.

Risks:
- `ivtv_get_input`/`ivtv_get_audio_input` index into static name arrays via `video_type - 1` / `audio_type - 1`; malformed table entries would misindex.
- Card behavior is table-driven; wrong GPIO masks or tuner mappings can silently break audio/video routing.
- Ordering of `ivtv_card_list[]` matters for variant detection and must stay aligned with enum-style indices in the header.

Study notes:
- Treat this as the hardware manifest layer.
- Note the split between `hw_all` desired hardware and later runtime `hw_flags` detection.
- Hauppauge cards are special: EEPROM data can override PCI-based assumptions.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-cards.h`
Purpose: shared card-model ABI for the ivtv driver. It defines supported card IDs, hardware feature bits, routing constants, GPIO descriptor structs, tuner/I2C metadata, and the main `struct ivtv_card`.

Important symbols/configuration:
- Card indices `IVTV_CARD_*` and `IVTV_CARD_LAST`; variant cards are defined after the base range.
- `enum ivtv_hw_bits` plus `IVTV_HW_*` bitmasks encode subdevices and IR blocks.
- Input constants like `IVTV_CARD_INPUT_VID_TUNER`, `IVTV_SAA71XX_*`, `IVTV_SAA717X_*`.
- `struct ivtv_card` aggregates board description: capabilities, chip inventory, inputs, outputs, GPIO behavior, tuner fallbacks, I2C probe sets, and PCI match table.

Dependencies/integration:
- Included by almost every ivtv source file.
- Its bit definitions drive I2C subdevice registration, GPIO subdevice behavior, capability exposure, and probe-time routing decisions.

Risks:
- Header comments explicitly warn that variant cards must stay last; index drift would desynchronize module parameter `cardtype`, `ivtv_card_list[]`, and autodetect logic.
- `name`/`comment` are mutable `char *` fields even though assigned string literals; code treats them as read-only.

Study notes:
- This header is the core schema for board support.
- The GPIO sub-structs are effectively declarative register programming tables consumed by `ivtv-gpio.c`.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-controls.c`
Purpose: V4L2/cx2341x control callbacks for encode/decode settings and volatile decoder timing state.

Important symbols/configuration:
- `ivtv_s_stream_vbi_fmt`: lazily allocates `vbi.sliced_mpeg_data[]`, toggles MPEG VBI insertion, and auto-populates a default sliced service set when needed.
- `ivtv_s_video_encoding`: adjusts active decoder subdevice format width for MPEG-1 half-width handling.
- `ivtv_s_audio_sampling_freq`: maps menu index to `44100/48000/32000` and pushes clock changes to audio subdevices.
- `ivtv_s_audio_mode`: stores dualwatch stereo mode state.
- `ivtv_g_pts_frame`: caches decoder timing from firmware mailbox command `CX2341X_DEC_GET_TIMING_INFO`.
- `ivtv_s_ctrl` handles decoder audio playback mode cluster by issuing `CX2341X_DEC_SET_AUDIO_MODE`.
- Exported ops tables: `ivtv_cxhdl_ops`, `ivtv_hdl_out_ops`.

Dependencies/integration:
- Relies on `struct ivtv` layout from `ivtv-driver.h`, mailbox helpers, VBI helpers, and the cx2341x/V4L2 control framework.
- Registered during probe in `ivtv-driver.c` via `itv->cxhdl.ops = &ivtv_cxhdl_ops`; decoder-only output controls are added for cards with video output.

Risks:
- Hardcoded `kmalloc(2049)` is called out in comment; size coupling to MPEG VBI insertion format is non-obvious.
- `ivtv_g_pts_frame` returns cached values if valid; cache invalidation correctness depends on code outside this file.
- Audio sampling frequency uses an index, not Hz directly, so caller/menu ordering must remain stable.

Study notes:
- This file is the main bridge between generic cx2341x controls and ivtv-specific hardware/mailbox behavior.
- The volatile PTS/frame controls are decoder-output specific, not general capture controls.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-controls.h`
Purpose: small interface header for ivtv control ops and decoder timing query.

Important symbols/configuration:
- Declares `ivtv_cxhdl_ops`, `ivtv_hdl_out_ops`, and `ivtv_g_pts_frame`.

Dependencies/integration:
- Consumed by probe/init code and any file that needs decoder PTS/frame reads.

Risks:
- Minimal; correctness depends entirely on the `.c` implementation.

Study notes:
- Useful as the narrow public surface for the control subsystem inside ivtv.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-driver.c`
Purpose: main PCI driver lifecycle: module params, card autodetection, struct initialization, PCI/I/O setup, subdevice loading, stream/control registration, first-open firmware init, and teardown.

Important symbols/configuration:
- Module params control card/tuner/radio selection, TV standard overrides, debug flags, buffer sizing, I2C mode/clock, YUV mode, and device numbering.
- `ivtv_process_options` chooses card/tuner/radio/std from params and PCI IDs.
- `ivtv_process_eeprom` refines Hauppauge detection via `tveeprom`, including PVR-500 dual-unit quirks and optional `newi2c` reopen.
- `ivtv_init_struct1` sets locks, worker thread, waitqueues, VBI/YUV defaults, DMA state.
- `ivtv_init_struct2` derives input counts, VBI sliced size, initial active input/audio mapping from card tables.
- `ivtv_setup_pci` enables PCI, DMA mask, MMIO regions, bus mastering, latency tuning, and a vendor-specific dword at config offset `0x40`.
- `ivtv_load_and_init_modules` probes/registers subdevices via I2C, resolves actual video/audio/muxer subdev pointers, adapts to hardware variants, and programs VBI decoder geometry.
- `ivtv_probe` is the full bind path; `ivtv_init_on_first_open` loads firmware, sets initial routing/frequency/std, enables interrupts, and initializes decoder state if present.
- `ivtv_remove` unwinds capture/decoding, firmware, IRQ worker, streams, I2C, controls, and VBI allocations.

Dependencies/integration:
- Central coordinator for cards, I2C, GPIO, firmware, mailbox, streams, IRQ, routing, controls, VBI, and YUV modules.
- Exports several symbols used by ivtv extensions such as `ivtvfb` and ALSA glue.

Risks:
- Card detection is layered and stateful: params, PCI IDs, EEPROM, and post-probe hardware probing can all alter final behavior.
- Failure handling spans many resources; the staged `goto` cleanup is correct-looking but easy to break in future edits.
- Worker thread is switched to FIFO scheduling, so hangs or excessive work there are high impact.
- Buffer-size params and VBI geometry affect memory layout and compatibility with runtime standard switching.

Study notes:
- Read this file first to understand the subsystem topology.
- The probe path identifies card metadata early, but final hardware truth comes after I2C probing in `ivtv_load_and_init_modules`.
- First-open firmware init is intentionally deferred, so device registration precedes hardware bring-up.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-driver.h`
Purpose: internal master header defining ivtv’s register map, stream types, debug/logging macros, per-stream/per-device state, DMA/VBI/YUV structs, and key helpers.

Important symbols/configuration:
- Memory/register layout: encoder/decoder/register MMIO offsets and sizes.
- Stream IDs `IVTV_ENC_*` / `IVTV_DEC_*`, output modes `OUT_*`, default I2C clock period.
- Debug flag bitmask macros and `IVTV_DEBUG_*` wrappers around `v4l2_*` logging.
- Core structs: `ivtv_options`, `ivtv_mailbox*`, `ivtv_stream`, `ivtv_open_id`, `vbi_info`, `yuv_playback_info`, and the large `struct ivtv`.
- MMIO helpers `read_reg`, `write_reg_sync`, `read_enc`, `read_dec`.
- V4L2 subdevice dispatch helpers `ivtv_call_hw`, `ivtv_call_all`.

Dependencies/integration:
- Included everywhere; this is the internal ABI between all ivtv source files.
- `struct ivtv` embeds nearly all cross-module state: controls, I2C, DMA, streams, VBI/YUV, OSD, and card metadata.

Risks:
- This is a high-coupling header; field semantics are shared implicitly across many files.
- Several flag namespaces are bit-position based; reuse mistakes would be catastrophic and hard to trace.
- Register access macros assume local variable name `itv`, which is convenient but brittle for refactors.

Study notes:
- Use this file to map any `itv->...` usage back to subsystem ownership.
- The `struct ivtv` layout shows which responsibilities are firmware-facing versus V4L2-facing.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-fileops.c`
Purpose: userspace stream/file lifecycle: open/close, read/write, poll, stream claiming, capture/decoding start/stop, VBI side-stream handling, radio switching, and buffer movement.

Important symbols/configuration:
- `ivtv_claim_stream` / `ivtv_release_stream`: ownership model for streams, including automatic VBI companion claims and reinsertion IRQ enable/disable.
- `ivtv_get_buffer`, `ivtv_read`, `ivtv_copy_buf_to_user`: read path with queue handling, MPEG byte swapping, VBI processing, embedded sliced-VBI extraction, EOS handling, and blocking/nonblocking behavior.
- `ivtv_write`: decode-path write handling, including YUV frame-size synchronization, queue filling, DMA scheduling, and VBI output writes for `VOUT`.
- `ivtv_start_capture`, `ivtv_stop_capture`, `ivtv_start_decoding`, `ivtv_stop_decoding`: high-level stream state transitions.
- `ivtv_v4l2_enc_poll` / `ivtv_v4l2_dec_poll`: readiness and event exposure.
- `ivtv_open` / `ivtv_v4l2_close`: firmware health checks, radio mode switching, mutual exclusion between MPG and YUV decode devices, and `ivtv_open_id` allocation.
- `ivtv_mute` / `ivtv_unmute`: encoder audio mute sequencing.

Dependencies/integration:
- Sits on top of queue, IRQ, VBI, YUV, routing, firmware, mailbox, and stream-control helpers.
- This is the primary bridge from V4L2 file operations to internal stream/DMA machinery.

Risks:
- Stream ownership rules are subtle, especially for internally used VBI streams and mixed app/internal consumption.
- MPEG read path scans byte streams for PES/pack markers to splice inserted VBI payloads; format assumptions are fragile.
- Blocking paths temporarily drop `serialize_lock` while waiting, so ordering with IRQ/DMA completion must stay correct.
- Radio open/close reprograms tuner/audio/crystal settings and assumes no concurrent capture on singular-file access.

Study notes:
- The queue model has distinct `q_free`, `q_full`, `q_io`, `q_dma`, `q_predma`.
- Capture and decode paths are structurally different: read-side pulls completed buffers, write-side stages data until firmware requests DMA.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-fileops.h`
Purpose: internal prototypes for V4L2 file operations and shared stream-claim helpers.

Important symbols/configuration:
- Declares open/read/write/close/poll functions plus capture/decode start/stop and mute helpers.
- Exposes `ivtv_claim_stream` / `ivtv_release_stream` for reuse by `ivtv-alsa` and other internal code.

Dependencies/integration:
- Included wherever stream lifecycle helpers are needed.

Risks:
- Minimal; the main coupling is that outside users of `ivtv_claim_stream` depend on its nuanced VBI side effects.

Study notes:
- This header marks which file-op helpers are treated as internal subsystem API rather than purely static implementation.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-firmware.c`
Purpose: firmware image loading, stop/start sequencing, mailbox discovery, decoder bootstrap MPEG injection, version reporting, and health-check/restart logic.

Important symbols/configuration:
- Firmware filenames/sizes: encoder, decoder, and `v4l-cx2341x-init.mpg`.
- `load_fw_direct`: synchronous request/load/size-check copy into device memory.
- `ivtv_halt_firmware`: ordered shutdown/reset of firmware processors and SDRAM refresh/precharge state.
- `ivtv_firmware_init`: halt, reload images, re-enable SPU/VPU, locate mailbox magic cookie, ping firmware, and run YUV filter check for decoder cards.
- `ivtv_init_mpeg_decoder`: sets decoder source parameters, starts playback, DMA-loads init MPEG, then stops playback.
- `ivtv_firmware_check`: pings encoder/decoder, performs audio liveness heuristics, and can restart firmware if idle.
- `ivtv_firmware_restart`: reload path that restores standards, decoder init, framebuffer/OSD state, and output routing.

Dependencies/integration:
- Heavily tied to mailbox commands, MMIO register definitions, YUV, routing, and driver state in `struct ivtv`.
- Invoked on first open, on health checks during open, and during remove/halt.

Risks:
- Firmware loading depends on exact byte sizes; mismatch is retried but otherwise fatal.
- Health-check logic uses decoder register equality and mailbox ping heuristics, so false positives/negatives are possible.
- Restart is only attempted when idle; active capture/decode failures degrade to `-EIO`.
- Magic-cookie mailbox search assumes firmware memory layout stability.

Study notes:
- This is the lowest-level device bring-up logic after PCI/MMIO mapping.
- The init MPEG file is a notable quirk: decoder startup is not purely command-driven.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-firmware.h`
Purpose: firmware subsystem interface.

Important symbols/configuration:
- Declares init, version query, halt, decoder bootstrap, and health-check entry points.

Dependencies/integration:
- Used by probe/first-open/file-op paths.

Risks:
- Minimal header surface; behavior complexity lives in the implementation.

Study notes:
- Good entry point list for following firmware lifecycle from higher-level code.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-gpio.c`
Purpose: board-specific GPIO support, including tuner reset lines, IR reset, and a GPIO-backed V4L2 subdevice for audio/video routing and mute/stereo/sample-rate control on boards without smarter I2C-controlled audio logic.

Important symbols/configuration:
- Register offsets: `IVTV_REG_GPIO_IN/OUT/DIR`.
- `ivtv_reset_ir_gpio`: PVR-150-specific IR reset pulse.
- `ivtv_reset_tuner_gpio`: XC2028 reset callback using `card->xceive_pin`.
- GPIO-backed subdev ops:
  - `subdev_s_clock_freq` maps sample rate to `gpio_audio_freq`.
  - `subdev_g_tuner` / `subdev_s_tuner` expose stereo/lang state via GPIO detect/mode bits.
  - `subdev_s_radio`, `subdev_s_audio_routing`, `subdev_s_video_routing` switch card routing by masks/tables.
  - `subdev_s_ctrl` implements `V4L2_CID_AUDIO_MUTE`.
- `ivtv_gpio_init`: applies initial direction/output values, sets Xceive pin high, registers the GPIO subdevice and its control handler.

Dependencies/integration:
- Consumes declarative GPIO tables from `struct ivtv_card`.
- Registered during probe before I2C init; later appears as `IVTV_HW_GPIO` subdevice for generic routing calls.

Risks:
- All GPIO behavior is table-driven; bad masks or initial values can break mute, input routing, tuner reset, or sample rate.
- `subdev_s_audio_routing` and `subdev_s_video_routing` accept small numeric input enums that must match upstream callers’ conventions.
- No synchronization beyond normal driver locking around direct GPIO register writes.

Study notes:
- This file turns passive card metadata into active hardware control.
- Boards with smarter audio/video chips bypass much of this via non-GPIO subdevices.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-gpio.h`
Purpose: GPIO subsystem interface.

Important symbols/configuration:
- Declares GPIO init plus IR/tuner reset helpers.

Dependencies/integration:
- Used by probe and I2C/tuner setup code.

Risks:
- Minimal; notable because `ivtv_reset_tuner_gpio` is passed as a tuner callback for XC2028.

Study notes:
- Small header, but the callback signature matters for tuner driver integration.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-i2c.c`
Purpose: custom I2C stack plus subdevice instantiation logic. It supports both a bespoke polled bit-banging implementation and fallback to `i2c-algo-bit`, motivated by historical bus/IR reliability issues.

Important symbols/configuration:
- Address and device-name tables `hw_addrs[]` / `hw_devicenames[]` must stay aligned with `IVTV_HW_*` bits.
- `ivtv_i2c_new_ir` and `ivtv_i2c_new_ir_legacy` instantiate IR receiver devices with board-specific `IR_i2c_init_data`.
- `ivtv_i2c_register` registers tuner, IR, and non-tuner I2C subdevices, including CX25840 platform data.
- `ivtv_find_hw` looks up registered subdevs by `grp_id`.
- Low-level custom I2C engine: `ivtv_setscl`, `ivtv_setsda`, `ivtv_ack`, `ivtv_sendbyte`, `ivtv_readbyte`, `ivtv_start`, `ivtv_stop`, `ivtv_write`, `ivtv_read`, `ivtv_xfer`.
- `init_ivtv_i2c` selects new-vs-old algorithm via module/card options, configures the adapter/client, and registers the bus.

Dependencies/integration:
- Depends on card metadata (`card_i2c`, `pvr150_workaround`, `card_name`) and V4L2 subdevice registration.
- Used by probe to expose all auxiliary chips; later all routing/control calls go through those registered subdevices.

Risks:
- Table ordering is critical: hardware bit positions, I2C addresses, and device names are coupled manually.
- Custom bus timing uses polling loops rather than explicit delays; portability and failure behavior are hardware-sensitive by design.
- Legacy IR probing intentionally collides with some possible addresses and is only safe after other desired devices are registered.
- `newi2c` reopen behavior for IR-blaster support changes active bus implementation after EEPROM parsing.

Study notes:
- This file is both bus driver and board-subdevice factory.
- The tuner path is special: radio, demod, and TV probe address lists are separate and card-specific.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-i2c.h`
Purpose: I2C subsystem interface for legacy IR probing, subdevice registration/lookup, and adapter lifecycle.

Important symbols/configuration:
- Declares `ivtv_i2c_new_ir_legacy`, `ivtv_i2c_register`, `ivtv_find_hw`, `init_ivtv_i2c`, `exit_ivtv_i2c`.

Dependencies/integration:
- Used by probe, card/module loading, and EEPROM-triggered I2C reopen logic.

Risks:
- Minimal header surface; most risk is in the custom implementation behind it.

Study notes:
- Useful map of the I2C subsystem’s public entry points inside ivtv.
