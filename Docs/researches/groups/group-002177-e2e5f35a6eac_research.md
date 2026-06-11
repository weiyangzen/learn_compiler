## `sources/bpf-next/drivers/media/pci/tw686x/tw686x-core.c`
- Purpose: PCI/V4L2 driver core for TW6864/65/68/69 capture cards; owns probe/remove, IRQ dispatch, DMA channel gating, and the hot-unplug/stress-workaround policy described in the file header.
- Important symbols/config: module params `dma_interval` and `dma_mode`; `tw686x_enable_channel()` queues DMA enable state into `pending_dma_*` instead of programming hardware immediately; `tw686x_dma_delay()` timer applies deferred DMA register writes; `tw686x_reset_channels()` temporarily disables faulting channels and schedules re-enable after 100 ms.
- Dependencies/integration: uses `reg_read/reg_write` and device layout from `tw686x.h`; calls into `tw686x_video_init/free/irq()` and `tw686x_audio_init/free/irq()`; binds PCI IDs via `tw686x_pci_tbl`; registers as a `pci_driver` and anchors V4L2 lifetime through `v4l2_dev.release`.
- Risks: behavior relies on timing hacks around DMA programming and reset; IRQ path mixes FIFO-error-derived resets with normal video/audio completion; remove path intentionally sets `dev->pci_dev = NULL` under lock so downstream vb2 ops must tolerate disappearing hardware.
- Study notes: the driver is explicitly optimized for unreliable hardware behavior rather than peak DMA efficiency; “memcpy” mode is the safe default and the delayed timer is central to understanding why channel enable/disable is indirect.

## `sources/bpf-next/drivers/media/pci/tw686x/tw686x-regs.h`
- Purpose: register map and bitfield definitions for TW686x DMA controller and video decoder blocks.
- Important symbols/config: array-generating macros `REG8_1/2/8`, `VDREG8`, `VDREG2`; DMA register indices such as `DMA_CMD`, `DMA_CHANNEL_ENABLE`, `DMA_PAGE_TABLE{0,1}_ADDR`; decoder controls like `BRIGHT`, `CONTRAST`, `SDT`, `VIDEO_FIELD_CTRL`; mode constants `TW686X_{FIELD,FRAME,SG}_MODE`.
- Dependencies/integration: included by both the core and video paths; array constants are indexed by channel number, so the rest of the driver treats registers as per-channel tables.
- Risks: register numbers are raw magic from hardware; misuse of shared-vs-per-channel SG tables depends on chip generation logic elsewhere; `TW686X_FIFO_ERROR(x)` is broad (`x & ~0xff`) and intentionally treats upper status bits as fault indicators.
- Study notes: this header is the ABI contract between driver logic and silicon; understanding the per-channel arrays is necessary before following `tw686x-video.c`.

## `sources/bpf-next/drivers/media/pci/tw686x/tw686x-video.c`
- Purpose: V4L2/video-buffer implementation for TW686x capture, including format negotiation, buffer lifecycle, per-channel controls, standard/input switching, and DMA backend selection.
- Important symbols/config: three DMA backends via `struct tw686x_dma_ops` (`memcpy`, contiguous, scatter-gather); supported formats are `UYVY`, `RGB565`, `YUYV`; `fps_map`, `tw686x_set_framerate()`, `tw686x_set_standard()`, `tw686x_set_format()` program the chip; queue ops are `tw686x_video_qops`.
- Dependencies/integration: consumes register definitions from `tw686x-regs.h`, shared state from `tw686x.h`, and core channel enable/disable helpers; hooks into vb2 with backend-specific `mem_ops`; `tw686x_video_irq()` is called by the shared IRQ handler in `tw686x-core.c`.
- Risks: queueing/refill is split between `vc->qlock` and device-level DMA state; SG mode has hardware-generation-specific table sharing rules; signal-loss/FIFO-error recovery resets channel state and may drop active buffers; memcpy mode trades safety for CPU/memory overhead.
- Study notes: the file is organized around “how buffers reach hardware” rather than around ioctls; start with `tw686x_video_init()`, then `tw686x_set_format()`, then the backend ops, then `tw686x_video_irq()`.

## `sources/bpf-next/drivers/media/pci/tw686x/tw686x.h`
- Purpose: shared TW686x driver definitions: device/channel structs, DMA op interface, helpers, and cross-file function declarations.
- Important symbols/config: `TYPE_MAX_CHANNELS` and `TYPE_SECOND_GEN` encode chip capabilities in `dev->type`; `struct tw686x_dev` holds PCI/MMIO/V4L2/audio state plus delayed-DMA timer and pending register shadows; `struct tw686x_video_channel` and `struct tw686x_audio_channel` carry queue/DMA state.
- Dependencies/integration: includes V4L2/vb2/PCI/audio headers and `tw686x-regs.h`; inline `reg_read/reg_write` define the MMIO access model for the whole driver.
- Risks: `reg_read/reg_write` assume `dev->mmio` is valid, so callers must respect hot-unplug signaling via `dev->pci_dev`; shared state is spread across device-level and per-channel locks.
- Study notes: `struct tw686x_dma_ops` is the abstraction boundary that lets one video stack support three memory/DMA strategies without changing vb2-facing logic.

## `sources/bpf-next/drivers/media/pci/zoran/Kconfig`
- Purpose: build-time configuration for the deprecated Zoran PCI MJPEG driver family and its board-specific/codec-specific options.
- Important symbols/config: `VIDEO_ZORAN` depends on `PCI`, `I2C_ALGOBIT`, `VIDEO_DEV`, `DEBUG_FS`, and excludes `ALPHA`; it selects vb2 DMA-contig and multiple decoder/encoder subdrivers based on board options; child symbols model board families (`DC30`, `BUZ`, `LML33`, `AVS6EYES`) and codec generation (`VIDEO_ZORAN_ZR36060`).
- Dependencies/integration: directly controls object inclusion in `Makefile` and `#ifdef CONFIG_VIDEO_ZORAN_*` branches inside `zoran_card.c`.
- Risks: board support is fragmented across config symbols; enabling the core without matching sub-options can compile code paths that reject runtime codec setup.
- Study notes: the file shows the driver’s historical layering: one PCI controller driver plus optional on-board codec/VFE chips and I2C subdevices.

## `sources/bpf-next/drivers/media/pci/zoran/Makefile`
- Purpose: object composition for the `zr36067` module.
- Important symbols/config: base objects are `zoran_device.o`, `zoran_driver.o`, `zoran_card.o`, `videocodec.o`; `zr36050.o` and `zr36016.o` are added only with `CONFIG_VIDEO_ZORAN_DC30`; `zr36060.o` is added with `CONFIG_VIDEO_ZORAN_ZR36060`.
- Dependencies/integration: mirrors Kconfig choices and the runtime codec bus in `videocodec.c`.
- Risks: runtime attachment logic in `zoran_card.c` assumes the relevant codec implementation was compiled in; otherwise setup fails with explicit errors.
- Study notes: this confirms that codec “modules” here are linked into the same top-level kernel module, then registered into an internal bus at runtime.

## `sources/bpf-next/drivers/media/pci/zoran/videocodec.c`
- Purpose: implements an internal codec registry/attachment bus between the Zoran master device and codec/VFE helper drivers.
- Important symbols/config: global singly linked `codeclist_top`; `videocodec_register/unregister()` manage codec templates; `videocodec_attach()` clones a matching template with `kmemdup()`, runs `setup()`, and tracks live instances in `attached_list`; `videocodec_detach()` calls `unset()` and removes the instance.
- Dependencies/integration: uses `videocodec.h` interfaces and Zoran logging helpers derived from `master->data`; debugfs dumping is provided by `videocodec_debugfs_show()`.
- Risks: global registry has no explicit locking, so it assumes serialized init/teardown/use; attach matching is only by flag subset, then callers separately verify `codec->type`; failure cleanup is manual.
- Study notes: this is not a generic kernel bus, just a lightweight in-driver plugin system used by `zoran_card.c` to wire controller, codec, and VFE together.

## `sources/bpf-next/drivers/media/pci/zoran/videocodec.h`
- Purpose: declares the internal codec API, command constants, marker structs, master/slave interfaces, and helper conversions back to `struct zoran`.
- Important symbols/config: `struct videocodec` defines setup/unset, mode/video/control callbacks, optional interrupt/image hooks, and codec identity flags/types; `struct videocodec_master` supplies register read/write callbacks and capability flags; many `CODEC_S_/G_` command IDs support JPEG target size, scale, APP/COM markers, and status.
- Dependencies/integration: includes `zoran.h` at the end so `videocodec_*_to_zoran()` can reinterpret `master->data`; shared by `videocodec.c` and per-chip codec files.
- Risks: API is loose and largely convention-based; `magic` and `type` are mostly advisory; data payloads for `control()` are untyped beyond command ID/size.
- Study notes: the long comment block is useful context; the actual code paths in this subset mainly use `set_mode`, `set_video`, `control`, and the master’s register callbacks.

## `sources/bpf-next/drivers/media/pci/zoran/zoran.h`
- Purpose: master shared header for the Zoran PCI MJPEG driver family.
- Important symbols/config: `struct zoran` aggregates V4L2 device/queue, I2C adapter, subdevs, attached codec/VFE handles, board metadata, timing/norm/input state, DMA ring bookkeeping (`stat_com`, `stat_comb`, `inuse[]`), and debug counters; `struct card_info` describes per-board routing, GPIO/GPCS wiring, norms, inputs, subdevices, and init hook.
- Dependencies/integration: includes vb2/V4L2/I2C/PCI and `zr36057.h`; exports `btread/btwrite` macros for MMIO access and `zrdev_*` logging wrappers used throughout the driver and codec helpers.
- Risks: the header exposes a large mutable shared state surface; many fields are coupled to invisible sequencing rules in `zoran_device.c` and `zoran_driver.c`.
- Study notes: `map_mode`, `codec_mode`, `queued_bufs`, and the `jpg_*` indices are the key state fields for streaming behavior.

## `sources/bpf-next/drivers/media/pci/zoran/zoran_card.c`
- Purpose: board detection/parameter handling layer for ZR36057/36067 cards; owns PCI probe/remove, board tables, I2C bus setup, videocodec attachment, debugfs, and default parameter validation.
- Important symbols/config: module params `card[]`, `default_input`, `default_mux`, `default_norm`, `video_nr[]`, `pass_through`; huge `zoran_cards[]` table maps board IDs to decoders/encoders, norms, GPIO wiring, codec types, and init callbacks; `zoran_check_jpg_settings()` validates/clamps compressed-capture geometry/decimation; `zoran_probe()` sequences DMA mask, PCI enable, IRQ, I2C, videocodec bus, codec attach, and hardware init.
- Dependencies/integration: bridges PCI IDs to `struct card_info`; uses `videocodec_init/attach`, `zoran_i2c_init`, `zoran_init_hardware`, and video queue/device setup from other files.
- Risks: runtime behavior is heavily board-table-driven; codec attachment first matches by flags, then rejects wrong `type`; probe error paths are long and partially asymmetric; AVS6EYES is explicitly not autodetectable.
- Study notes: this file explains the driver’s historical hardware matrix better than any other source in the subset; read it before the low-level device file.

## `sources/bpf-next/drivers/media/pci/zoran/zoran_card.h`
- Purpose: small shared declarations for the board/probe layer.
- Important symbols/config: `BUZ_MAX` caps supported cards at 4; exports `zoran_template`, JPEG settings helpers, video release hook, and the `zr36016_write()` helper used across files.
- Dependencies/integration: included by card/device/driver code.
- Risks: the fixed `BUZ_MAX` limit is enforced in probe and can reject additional devices.
- Study notes: mostly a boundary/header hygiene file.

## `sources/bpf-next/drivers/media/pci/zoran/zoran_device.c`
- Purpose: low-level hardware control for the ZR36057/36067 controller: GPIO, guest-bus “post office” access, raw capture setup, JPEG engine programming, DMA ring feed/reap, IRQ handling, PCI bus mastering, and hardware reset/init.
- Important symbols/config: `GPIO()`, `post_office_{wait,write,read}()`, `jpeg_codec_sleep/reset()`, `zr36057_set_memgrab()`, `zr36057_enable_jpg()`, `zoran_feed_stat_com()`, `zoran_reap_stat_com()`, `zoran_irq()`, `zr36057_restart()`; module param `lml33dpath` alters LML33 routing behavior.
- Dependencies/integration: uses board wiring from `struct card_info`, timing from `zr->timing`, codec/VFE callbacks through `struct videocodec`, and buffer state from vb2 queues managed in `zoran_driver.c`.
- Risks: `post_office_wait()` has a TODO and can spin indefinitely; JPEG/raw streaming requires precise sequencing of controller, codec, and decoder/encoder subdevices; queue/DMA state is shared between IRQ and userspace paths under spinlocks and manual counters.
- Study notes: `zoran_feed_stat_com()` and `zoran_reap_stat_com()` are the core of compressed streaming; raw capture instead uses `zr_set_buf()` plus VSync-triggered IRQ completion.

## `sources/bpf-next/drivers/media/pci/zoran/zoran_device.h`
- Purpose: declarations for low-level controller/JPEG/I2C-helper APIs and convenience macros for subdevice calls.
- Important symbols/config: exports GPIO, post-office accessors, JPEG control, raw capture toggles, IRQ entrypoint, PCI master helpers, hardware init/reset, and `decoder_call` / `encoder_call` wrappers.
- Dependencies/integration: shared by the probe layer, ioctl/queue layer, and codec-specific code.
- Risks: a number of declared functions depend on hidden sequencing and lock assumptions rather than typed contracts.
- Study notes: useful as the quick index to where hardware-manipulating logic lives.

## `sources/bpf-next/drivers/media/pci/zoran/zoran_driver.c`
- Purpose: V4L2-facing capture/format/queue layer for the Zoran driver, covering raw capture and MJPEG capture/playback modes on top of vb2 DMA-contig.
- Important symbols/config: `zoran_formats[]` enumerates raw RGB/YUV plus MJPEG; ioctls implement format, norm, input, crop/selection, and streaming control; queue ops are `zr_video_qops`; `zr_vb2_start_streaming()` chooses raw vs JPEG init path based on `map_mode`; `zr_set_buf()` programs raw capture buffer addresses.
- Dependencies/integration: leans on `zoran_device.c` for hardware actions and `zoran_card.c`/`zoran.h` for validated settings and board limits; `zoran_template` is used during device registration.
- Risks: raw and compressed modes share one queue/device with mode-dependent semantics; `zoran_v4l_set_format()` overwrites `buffer_size` before comparing against itself, so the “available buffer size” check does not enforce a preexisting capacity; output/playback support is partially disabled/commented yet still shapes mode naming.
- Study notes: `map_mode` is the key dispatcher for almost every ioctl and queue path; MJPEG format setters rewrite decimation/crop indirectly instead of preserving requested dimensions exactly.

## `sources/bpf-next/drivers/media/pci/zoran/zr36016.c`
- Purpose: videocodec implementation for the ZR36016 VFE chip.
- Important symbols/config: local read/write and indirect register access via the master callbacks; `zr36016_basic_test()` probes connectivity by round-tripping `ZR016I_PAX_LO`; `zr36016_init()` writes mode/setup/window registers; codec API methods are `zr36016_set_mode`, `zr36016_set_video`, `zr36016_control`, `zr36016_unset/setup`.
- Dependencies/integration: registered into the internal videocodec bus and attached by `zoran_card.c`; uses `videocodec_to_zoran()` for logging and master I/O.
- Risks: setup trusts master-provided norm/geometry; comments note odd hardware quirks around offsets/decimation; `ZR016_COMPRESSION` and `ZR016_EXPANSION` share the same bit in the header, so behavior depends on the other mode bits written in `ZR016_MODE`.
- Study notes: this chip is treated as a simple front-end processor, not a full JPEG engine; most `control()` commands are stubs.

## `sources/bpf-next/drivers/media/pci/zoran/zr36016.h`
- Purpose: ZR36016 private state and register/bit definitions.
- Important symbols/config: `struct zr36016` tracks mode, geometry, decimation, version, and backpointer to `struct videocodec`; direct registers `ZR016_GOSTOP/MODE/IADDR/IDATA`; indirect window/setup register addresses and mode/setup bit constants.
- Dependencies/integration: consumed only by `zr36016.c` and callers that need the public init/cleanup entrypoints.
- Risks: several symbolic names encode hardware assumptions directly; the shared value of `ZR016_COMPRESSION` and `ZR016_EXPANSION` is non-obvious.
- Study notes: pairing this with `zr36016_init()` is enough to reconstruct the chip programming model.

## `sources/bpf-next/drivers/media/pci/zoran/zr36050.c`
- Purpose: videocodec implementation for the ZR36050 JPEG processor.
- Important symbols/config: connectivity test via SOF marker memory writes; hardcoded baseline JPEG tables `zr36050_dqt` and `zr36050_dht`; helpers build SOF/SOS/DRI segments; `zr36050_init()` programs either compression or expansion mode and computes target code volume from requested quality/size.
- Dependencies/integration: attached through the internal codec bus and driven by `zoran_device.c` through `set_video`, `set_mode`, and `control`; APP/COM marker data comes from userspace-facing JPEG settings.
- Risks: many codec assumptions are hardcoded to baseline 4:2:2 JPEG; timing waits poll for up to ~200 ms; bitrate/size control math is heuristic; the code writes large table blocks byte-by-byte through the master register API.
- Study notes: compared with ZR36060, this is a more table-preload-centric implementation and exposes JPEG metadata handling more explicitly.

## `sources/bpf-next/drivers/media/pci/zoran/zr36050.h`
- Purpose: ZR36050 private state and register/bit definitions.
- Important symbols/config: `struct zr36050` stores codec mode, frame size, target/real code volumes, scale factor, restart interval, sampling ratios, and APP/COM markers; register addresses cover mode, rate-control, status, and embedded marker memory regions; macros define mode and marker-enable bits.
- Dependencies/integration: used by `zr36050.c`.
- Risks: header duplicates some mode-bit defines; many register names reflect internal JPEG segment RAM layout rather than typical control registers.
- Study notes: the large contiguous index ranges (`SOF_IDX`, `DQT_IDX`, `DHT_IDX`, etc.) explain why the implementation treats the chip as writable memory for JPEG headers/tables.

## `sources/bpf-next/drivers/media/pci/zoran/zr36057.h`
- Purpose: MMIO register map and bit definitions for the ZR36057/36067 PCI controller.
- Important symbols/config: covers VFE geometry/scaler registers, raw capture DMA pointers, interrupt status/control, I2C bus register, JPEG mode/control registers, sync/active-area parameters, post office register, and guest-bus controls.
- Dependencies/integration: foundational hardware ABI for `zoran_device.c`, `zoran_driver.c`, and `zoran.h` macros.
- Risks: several fields share positional constants rather than masks, so callers must shift carefully; hardware semantics are subtle enough that driver comments repeatedly reference undocumented quirks.
- Study notes: read alongside `zoran_device.c`; almost every write there maps directly onto a symbol here.

## `sources/bpf-next/drivers/media/pci/zoran/zr36060.c`
- Purpose: videocodec implementation for the ZR36060 JPEG/VFE chip.
- Important symbols/config: module param `low_bitrate` halves the effective bitrate target for Buz compatibility; connectivity test checks device/revision ID; like ZR36050, it ships fixed DQT/DHT tables plus generated SOF/SOS/DRI segments; `zr36060_set_video()` programs video polarity, scaling, sync generation, active/subimage windows, and code size targets.
- Dependencies/integration: attached through the videocodec bus; used by both controller and board logic for full JPEG codec and, on some boards, VFE duties.
- Risks: initialization is dense and timing-sensitive; quality-to-target-size math is heuristic and optionally altered by a global compatibility knob; it trusts master-provided capture geometry and polarity data.
- Study notes: this is the most featureful codec helper in the subset; unlike ZR36050 it directly configures a richer video front-end register block.

## `sources/bpf-next/drivers/media/pci/zoran/zr36060.h`
- Purpose: ZR36060 private state and register/bit definitions.
- Important symbols/config: `struct zr36060` mirrors the ZR36050 state model with status, bitrate target, sampling, restart interval, and marker data; register map includes loader, codec status/mode, marker enables, interrupt mask/status, video polarity/scaling, sync generator, active/subimage windows, and marker memory regions.
- Dependencies/integration: consumed by `zr36060.c`.
- Risks: many register semantics are only clear when paired with the implementation comments; bit-level polarity definitions invert meaning relative to ZR360x7 in some cases, which the implementation compensates for explicitly.
- Study notes: this header shows why `zr36060_set_video()` is much more elaborate than the ZR36050 version: the chip exposes direct sync/window programming.
