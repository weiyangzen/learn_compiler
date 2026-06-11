## `sources/bpf-next/drivers/media/pci/cx25821/cx25821.h`
- Purpose: primary public header for the `cx25821` PCIe bridge driver. It defines the driver’s core data model, register-access macros, SRAM channel metadata, and cross-file function prototypes.
- Important symbols: `struct cx25821_dev`, `struct cx25821_channel`, `struct cx25821_buffer`, `struct cx25821_i2c`, `struct cx25821_video_out_data`, `struct sram_channel`, `struct cx25821_riscmem`; format/TV-norm descriptors `cx25821_fmt` and `cx25821_tvnorm`.
- Configuration/constants: hard limits such as `MAX_DECODERS`, `MAX_ENCODERS`, `MAX_VID_CHANNEL_NUM`, `MAX_VID_CAP_CHANNEL_NUM`, resource bitmasks `RESOURCE_VIDEO0..11`, supported analog norms `CX25821_NORMS`, SRAM channel IDs `SRAM_CH00..11`.
- Dependencies: Linux PCI/I2C/interrupt/mutex APIs, V4L2 + vb2 (`vb2_v4l2_buffer`, `vb2_queue`), and local register/SRAM/audio headers (`cx25821-reg.h`, `cx25821-sram.h`, `cx25821-audio.h`).
- Integration role: this is the ABI glue between capture, I2C, SRAM/RISC, GPIO, Medusa decoder control, and audio/video upstream code. The `cx_read/cx_write/cx_andor` macros assume a local `dev` pointer and direct MMIO access.
- Risks: many fields are effectively hardware-state mirrors with little type safety; board/resource/channel limits are compile-time fixed; logging/register macros depend on local naming conventions; `char *name` fields in descriptors are non-const even though they look static.
- Study notes: follow the prototypes for `cx25821_risc_*`, `cx25821_sram_channel_setup*`, Medusa controls, and I2C helpers when reading the `.c` files; the header shows the subsystem boundaries clearly even though it contains no behavior.

## `sources/bpf-next/drivers/media/pci/cx88/Kconfig`
- Purpose: build-time feature matrix for the `cx88` family.
- Important configs: `VIDEO_CX88` is the base analog/video core; `VIDEO_CX88_ALSA` enables DMA audio capture; `VIDEO_CX88_BLACKBIRD` enables cx23416 MPEG encoder cards; `VIDEO_CX88_DVB` enables DVB/ATSC; `VIDEO_CX88_ENABLE_VP3054` and hidden `VIDEO_CX88_VP3054` cover the secondary I2C bus path; hidden `VIDEO_CX88_MPEG` turns on the shared MPEG-function object.
- Dependency structure: base driver depends on `VIDEO_DEV && PCI && I2C && RC_CORE`; ALSA depends on `VIDEO_CX88 && SND`; DVB depends on `VIDEO_CX88 && DVB_CORE`; Blackbird depends on `VIDEO_CX88`.
- Selects: pulls in `I2C_ALGOBIT`, `VIDEOBUF2_DMA_SG`, `VIDEO_TUNER`, `VIDEO_TVEEPROM`, and many frontend/tuner drivers under `MEDIA_SUBDRV_AUTOSELECT`.
- Integration role: controls which source files in the local `Makefile` become modules and which third-party tuner/demod drivers are available for runtime attach.
- Risks: hidden defaults (`VIDEO_CX88_MPEG`, `VIDEO_CX88_VP3054`) mean functionality can appear indirectly; `MEDIA_SUBDRV_AUTOSELECT` can pull a wide demod/tuner surface into the build; module names differ by feature (`cx8800`, `cx88-alsa`, `cx88-dvb`, `cx88-blackbird`).
- Study notes: map these symbols directly to the `Makefile` object groups before tracing code paths.

## `sources/bpf-next/drivers/media/pci/cx88/Makefile`
- Purpose: object composition for the `cx88` driver family.
- Important groupings: `cx88xx-objs` holds shared/card/core/I2C/audio/input logic; `cx8800-objs` is analog video/VBI; `cx8802-objs` is the shared MPEG-function transport layer.
- Build outputs: `CONFIG_VIDEO_CX88` builds `cx88xx.o` and `cx8800.o`; `CONFIG_VIDEO_CX88_MPEG` builds `cx8802.o`; feature modules add `cx88-alsa.o`, `cx88-blackbird.o`, `cx88-dvb.o`, `cx88-vp3054-i2c.o`.
- Dependencies: explicit include paths add in-tree tuner and DVB frontend headers from `drivers/media/tuners` and `drivers/media/dvb-frontends`.
- Integration role: reflects the hardware split across PCI functions: base analog/video, function-1 ALSA audio, and function-2 MPEG/DVB/encoder support.
- Risks: shared functionality is spread across multiple modules, so symbol ownership is easy to miss; `cx8802.o` is only built through the hidden MPEG Kconfig path.
- Study notes: when tracking a symbol, first decide whether it belongs to shared core (`cx88xx`), analog (`cx8800`), or MPEG-side (`cx8802` + feature module).

## `sources/bpf-next/drivers/media/pci/cx88/cx88-alsa.c`
- Purpose: ALSA capture driver for cx2388x PCI function `#1`, using downstream audio DMA into an ALSA PCM capture stream.
- Important symbols: `struct cx88_audio_dev`, `struct cx88_audio_buffer`; DMA lifecycle helpers `cx88_alsa_dma_init/map/unmap/free`, `dsp_buffer_free`; hardware control `_cx88_start_audio_dma`, `_cx88_stop_audio_dma`; IRQ handlers `cx8801_irq` and `cx8801_aud_irq`; ALSA ops `snd_cx88_pcm_open/hw_params/hw_free/trigger/pointer`; mixer controls for volume, mute, source switch, and WM8775 ALC.
- Dependencies: shared core APIs from `cx88.h`/`cx88-reg.h`, SRAM channel `SRAM_CH25`, RISC builder `cx88_risc_databuffer`, ALSA core/PCM/control APIs, PCI DMA mapping, and optional WM8775 audio subdevice control.
- Integration role: separate PCI driver bound to device IDs `14f1:8801` and `14f1:8811`, but it shares the underlying `cx88_core` via `cx88_core_get/put`. It programs audio IRQs and downstream DMA independently of the analog/video driver.
- Risks: `snd_cx88_hw_params()` frees `buf` on failure but does not visibly clean up partially allocated `vaddr`/`sglist`/RISC state on every error path; period arithmetic assumes periods are powers of two; IRQ loop protection disables audio interrupts after repeated storms; the driver fixes sample format/rate to 48 kHz stereo S16_LE only.
- Study notes: read this together with `cx88_core.c`’s SRAM/RISC helpers. The key runtime path is `hw_params -> risc program -> trigger START -> IRQ period_elapsed`.

## `sources/bpf-next/drivers/media/pci/cx88/cx88-blackbird.c`
- Purpose: V4L2 MPEG-capture driver for cx23416-based “blackbird” encoder boards connected through the cx2388x host port.
- Important symbols: host-port helpers `host_setup`, `memory_read/write`, `register_read/write`; firmware mailbox path `blackbird_mbox_func`, `blackbird_api_cmd`, `blackbird_find_mailbox`, `blackbird_load_firmware`; codec lifecycle `blackbird_initialize_codec`, `blackbird_start_codec`, `blackbird_stop_codec`; vb2 ops and V4L2 ioctls; `cx8802_blackbird_driver`.
- Dependencies: shared MPEG-side device `struct cx8802_dev`, firmware loader (`CX2341X_FIRM_ENC_FILENAME`), cx2341x control handler APIs, vb2 DMA-SG capture buffers, tuner/video helpers from the shared core, and host-port GPIO/MMIO registers.
- Integration role: plugs into the shared `cx8802` function-2 framework as `CX88_MPEG_BLACKBIRD`, exposes a `video_device` producing `V4L2_PIX_FMT_MPEG`, and arbitrates hardware access on boards that can also run DVB or analog functions.
- Risks: many firmware/API call return codes are ignored after initialization; `blackbird_register_video()`’s failure is not checked in probe; mailbox search linearly scans the uploaded firmware image; behavior depends on board-specific GPIO bus muxing, especially HVR1300 acquire/release hooks.
- Study notes: the essential mental model is “cx88 host interface + uploaded cx23416 firmware + mailbox command API”. The vb2 layer is comparatively standard; the firmware protocol is the unusual part.

## `sources/bpf-next/drivers/media/pci/cx88/cx88-cards.c`
- Purpose: board database and platform bring-up layer for the cx88 family.
- Important symbols: module params `tuner[]`, `radio[]`, `card[]`, `latency`, `disable_ir`; giant `cx88_boards[]` table of per-board GPIO/input/audio/tuner metadata; `cx88_subids[]` PCI subsystem ID map; EEPROM decoders `leadtek_eeprom`, `hauppauge_eeprom`, `gdi_eeprom`; tuner reset callbacks `cx88_tuner_callback` and board-specific helpers; bring-up functions `cx88_card_setup_pre_i2c`, `cx88_card_setup`, `cx88_setup_xc3028`; lifetime/setup `cx88_get_resources` and `cx88_core_create`.
- Dependencies: shared `cx88.h`, tuner-specific headers (`tea5767.h`, `xc4000.h`), V4L2 I2C helper registration, IR and I2C init routines, and MMIO GPIO manipulation from the shared core.
- Integration role: this file decides what hardware variant exists, how to reset and mux it, which tuners/demods to probe, and what runtime callbacks later DVB/analog code will rely on.
- Risks: the behavior is dominated by hardcoded tables and GPIO magic values; wrong autodetection or wrong `card=` override can misconfigure buses; some tuner probing is intentionally broad; several board paths depend on precise reset timing and undocumented side effects.
- Study notes: start with `cx88_core_create()`, then follow `boardnr` through `cx88_card_setup_pre_i2c()`, `cx88_i2c_init()`, and `cx88_card_setup()`. The board tables are the source of truth for most later conditionals.

## `sources/bpf-next/drivers/media/pci/cx88/cx88-core.c`
- Purpose: shared runtime core for cx88 devices: DMA/RISC generation, SRAM channel programming, interrupt handling, reset/shutdown, video norm/scaling, and shared core lifetime management.
- Important symbols: RISC builders `cx88_risc_field`, `cx88_risc_buffer`, `cx88_risc_databuffer`; static SRAM map `cx88_sram_channels[]`; `cx88_sram_channel_setup` and debug dump helpers; IRQ helpers `cx88_core_irq`, `cx88_print_irqbits`, `cx88_wakeup`; device state control `cx88_shutdown`, `cx88_reset`; video programming `cx88_set_scale`, `cx88_set_tvnorm`, `set_pll`, `set_tvaudio`; shared-instance lifetime `cx88_core_get`/`cx88_core_put`.
- Dependencies: shared register macros and board/input metadata from `cx88.h`, DMA coherent allocation, vb2 buffer completion, V4L2 control/device infrastructure, plus IR/I2C helper hooks implemented elsewhere.
- Integration role: every higher-level module in this subset depends on it. ALSA uses CH25 audio DMA, DVB/blackbird use CH28 transport DMA, analog video uses CH21-24, and board setup/lifetime paths share the same `cx88_core`.
- Risks: DMA programming is page-boundary sensitive and encoded manually; many helpers assume valid MMIO and a stable `core`; `cx88_set_tvnorm()` refuses changes while capture queues are busy; audio DMA helpers intentionally no-op if ALSA already owns downstream DMA.
- Study notes: understand `cx88_sram_channels[]` first, then how `cx88_risc_*` emits programs, then how `cx88_sram_channel_setup()` binds those programs to hardware. That explains most other files.

## `sources/bpf-next/drivers/media/pci/cx88/cx88-dsp.c`
- Purpose: software stereo/SAP detection for analog audio using samples from the audio/RDS FIFO.
- Important symbols: fixed-point trig/Goertzel helpers `int_cos`, `int_goertzel`; magnitude helpers `freq_magnitude`, `noise_magnitude`; detectors `detect_a2_a2m_eiaj`, `detect_btsc`; FIFO reader `read_rds_samples`; exported decision function `cx88_dsp_detect_stereo_sap`.
- Dependencies: shared core state (`core->tvaudio`, `core->last_change`), audio DMA/RDS FIFO SRAM channel `SRAM_CH27`, audio control registers, jiffies timing, and integer math helpers.
- Integration role: optional analysis logic layered on top of the shared audio path; it does not drive DMA itself, it consumes samples if audio/RDS capture is already enabled.
- Risks: BTSC detection is effectively unfinished and returns `UNSET`; several frequency constants are explicitly marked as probably needing adjustment; detection is gated on assumed FIFO sample rates and a fixed 500 ms settling delay after audio standard changes.
- Study notes: this file is self-contained DSP logic. If stereo autodetection is wrong, the first things to verify are the baseband frequency constants and whether CH27 sample timing matches the assumptions in the comments.

## `sources/bpf-next/drivers/media/pci/cx88/cx88-dvb.c`
- Purpose: DVB/ATSC transport-stream driver for cx2388x cards using the shared MPEG function.
- Important symbols: vb2 queue ops for TS buffers; bus arbitration `cx88_dvb_bus_ctrl`; I2C-gate helper `cx88_dvb_gate_ctrl`; many frontend/tuner config structs; tuner attach helpers `attach_xc3028`, `attach_xc4000`; frontend allocation `cx8802_alloc_frontends`; board-specific attach matrix `dvb_register`; `cx8802_dvb_driver` plus acquire/release callbacks for shared-hardware boards.
- Dependencies: shared `cx88` core and `cx8802` transport layer, `vb2_dvb`, a large set of frontend/tuner drivers (`mt352`, `zl10353`, `cx22702`, `lgdt330x`, `cx24123`, `cx24116`, `ds3000`, etc.), optional VP3054 secondary I2C bus, and board-specific tuner callbacks from `cx88-cards.c`.
- Integration role: function-2 digital-TV path. It sets up TS DMA buffers, attaches the correct demod/tuner stack per `boardnr`, and coordinates shared bus/hardware access with other MPEG-side users such as blackbird.
- Risks: highly board-specific attach logic with extensive GPIO/reset ordering; `dvb_buf_tscnt` affects both packet count and buffer count globally; multi-frontend boards rely on gate control and `active_fe_id` for safe bus switching; attach failures can leave only partially initialized hardware state.
- Study notes: trace one board at a time through `dvb_register()` and then through `cx8802_dvb_advise_acquire()`. The key concepts are TS buffer setup, demod/tuner attachment, and bus arbitration on hybrid boards.
