## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-g723.c`
- Purpose: ALSA capture support for SOLO6x10 G.723 audio DMA pages, plus per-channel mixer gain control backed by Techwell chips.
- Important symbols/config:
  - `G723_FDMA_PAGES`, `G723_PERIOD_BYTES`, `G723_PERIOD_BLOCK`, `G723_FRAMES_PER_PAGE` define the hardware ring layout: 32 x 1 KiB pages, each page containing 48-byte per-channel slices.
  - `solo_g723_config()` programs `SOLO_AUDIO_*` registers: sample rate fixed at `8000`, bitrate fixed at `25`, channels `0-15` encode and `16-19` decode via `OUTMODE_MASK`.
  - `struct solo_snd_pcm` stores per-open runtime state, a small coherent DMA bounce buffer, and an `on` flag for IRQ participation.
- Dependencies/integration:
  - Uses ALSA PCM core and mixer control APIs.
  - Pulls audio gain from `tw28_get_audio_gain()` / `tw28_set_audio_gain()`.
  - Uses the generic SOLO P2M engine (`solo_p2m_dma_t`) to copy audio slices from external SDRAM.
  - `solo_g723_isr()` is the IRQ-side bridge to `snd_pcm_period_elapsed()`.
- Risks:
  - `snd_solo_pcm_copy()` processes `count / G723_FRAMES_PER_PAGE`; any non-aligned remainder is ignored rather than rejected.
  - Mixer `get`/`put` derive channel from `value->id.numid - 1`, which is tied to ALSA control numbering rather than an explicit channel field.
  - `solo_i2c`/Techwell failures are not surfaced here; mixer calls assume the lower layer works.
- Study notes:
  - ALSA “chip” pointer is temporarily repointed from `solo_dev` to `solo_snd_pcm` during open, then restored on close.
  - The PCM hardware definition is intentionally rigid: mono, 8 kHz, unsigned 8-bit, exactly 32 periods of 48 bytes.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-gpio.c`
- Purpose: programs board GPIO defaults and optionally exposes a reduced GPIO view through gpiolib.
- Important symbols/config:
  - `solo_gpio_mode()` writes `SOLO_GPIO_CONFIG_0/1` for GPIO 0-15 and extended GPIO 16-31.
  - `solo_gpio_config()` reserves GPIO 4/5 (`0x30`) for video reset, marks GPIO 0-3 as special video pins, GPIO 8-15 as relays, GPIO 16-31 as inputs.
  - With `CONFIG_GPIOLIB`, exported offsets map to physical pins 8-31 only.
- Dependencies/integration:
  - Uses `solo_reg_read/write()` against `SOLO_GPIO_*` registers.
  - `solo_gpio_init()` must run early because it resets video hardware and establishes relay/input direction.
- Risks:
  - `solo_gpio_init()` returns `-1` on `gpiochip_add_data()` failure instead of the real errno.
  - `solo_gpiochip_get()` always reads `SOLO_GPIO_DATA_IN`, even for relay outputs; that may not reflect the last driven output state.
  - GPIO 0-7 are intentionally hidden because the driver treats them as board-internal.
- Study notes:
  - Exit path clears `0x30` and re-runs full GPIO config, so teardown is not a no-op.
  - `get_direction()` returns Linux GPIO semantics (`1` input, `0` output), but only modes `0` and `1` are treated as valid.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-i2c.c`
- Purpose: custom interrupt-driven I2C master for the SOLO6x10 controller, plus byte helpers for Techwell/SAA access.
- Important symbols/config:
  - File-level comment explicitly says the implementation is architecturally wrong for shared bus hardware.
  - `solo_i2c_start()`, `solo_i2c_handle_read()`, `solo_i2c_handle_write()`, and `solo_i2c_isr()` implement the bus state machine using `solo_dev->{i2c_state,i2c_msg,i2c_msg_num,i2c_msg_ptr}`.
  - `solo_i2c_master_xfer()` serializes all activity with `i2c_mutex`, enables `SOLO_IRQ_IIC`, kicks the state machine, then sleeps on `i2c_wait`.
- Dependencies/integration:
  - Registers two Linux `i2c_adapter`s even though both funnel into the same hardware engine.
  - Used by Techwell and SAA configuration code through `solo_i2c_readbyte()` / `solo_i2c_writebyte()`.
- Risks:
  - The top comment is the main warning: the controller handles one I2C event at a time, but the logical design still exposes multiple adapters.
  - `solo_i2c_readbyte()` and `solo_i2c_writebyte()` ignore `i2c_transfer()` return values.
  - If the adapter lookup fails in `solo_i2c_master_xfer()`, it returns `num`, which looks like success rather than an error.
  - Timeout/signal handling returns “messages completed” rather than a specific failure code.
- Study notes:
  - `SOLO_IIC_CH_SET(solo_dev->i2c_id)` multiplexes the logical adapter into one controller.
  - `solo_i2c_stop()` both disables the IRQ and wakes the sleeping transfer thread.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-jpeg.h`
- Purpose: static JPEG bitstream templates used to synthesize MJPEG frames from hardware payloads.
- Important symbols/config:
  - `jpeg_header[]` is the baseline header blob.
  - `SOF0_START` marks the SOF0 segment offset used for width/height patching.
  - `DQT_START`, `DQT_LEN`, and `jpeg_dqt[4][DQT_LEN]` provide four quantization table presets.
- Dependencies/integration:
  - `solo_update_mode()` in the encoder path patches geometry and swaps in a quantization table chosen by `solo_g_jpeg_qp()`.
- Risks:
  - Offsets are hard-coded byte positions; any header layout change would silently break size or quantization patching.
- Study notes:
  - This header is effectively part of the driver’s userspace-visible bitstream ABI for MJPEG capture.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-offsets.h`
- Purpose: computes the external SDRAM memory map shared by display, OSD, motion, audio, capture, reference, MPEG, and JPEG engines.
- Important symbols/config:
  - `SOLO_*_EXT_ADDR` / `SOLO_*_EXT_SIZE` macros build a packed layout from `solo_dev->{type,sdram_size,nr_chans}`.
  - `SOLO_CAP_PAGE_SIZE` and `SOLO_CAP_EXT_SIZE()` size capture buffers conservatively.
  - `SOLO_MP4E_EXT_SIZE()` and `SOLO_JPEG_EXT_SIZE()` use `clamp()` to partition remaining SDRAM between MPEG and JPEG while preserving a minimum JPEG reservation.
- Dependencies/integration:
  - This header underpins DMA addresses used in audio, display capture, motion, and encoder code.
  - `solo_p2m_init()` validates `SOLO_SDRAM_END(solo_dev) <= sdram_size`.
- Risks:
  - Arithmetic is all macro-based and tightly coupled to device fields; misuse can produce invalid regions with no type checking.
  - `__SOLO_JPEG_MIN_SIZE(__solo)` is defined twice identically.
- Study notes:
  - The layout is dynamic, not fixed: 6010 vs 6110, channel count, and detected SDRAM size all affect addresses.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-p2m.c`
- Purpose: generic PCI-to-memory DMA engine for moving data between host buffers and SOLO SDRAM.
- Important symbols/config:
  - Module params `multi_p2m` and `desc_mode` enable multi-channel / descriptor mode on supported 6010 hardware.
  - `solo_p2m_dma()` maps a normal CPU buffer for DMA and delegates to `solo_p2m_dma_t()`.
  - `solo_p2m_dma_desc()` submits either a descriptor chain or a single descriptor sequence, waits on a completion, and reports timeout/error.
  - `solo_p2m_fill_desc()` encodes hardware descriptor fields (`cfg`, `ctrl`, addresses, repeat mode).
  - `solo_p2m_init()` configures P2M registers, enables P2M IRQs, and probes SDRAM size by DMA loopback tests.
- Dependencies/integration:
  - Used by audio, display capture, encoder header reads, and frame extraction.
  - Depends on register macros from `solo6x10-regs.h` and memory map macros from `solo6x10-offsets.h`.
- Risks:
  - Descriptor arrays are used with a 1-based convention (`desc[1]` is the first real item); callers must match that convention.
  - Timeout only returns `-EAGAIN` and increments `p2m_timeouts`; recovery is minimal.
  - `solo_p2m_error_isr()` marks all channels errored if `SOLO_PCI_ERR_P2M` or `_DESC` is seen.
- Study notes:
  - The manual fallback path exists because descriptor mode is not reliable on all chips.
  - `solo_reg_write()` flush behavior matters here because hardware programming is register-order sensitive.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-regs.h`
- Purpose: authoritative register and bitfield map for the SOLO6x10 hardware block set.
- Important symbols/config:
  - Covers system, DMA, IRQ, P2M, video input/output, motion, encoder/decoder, GPIO, I2C, UART, timers, audio, and watchdog registers.
  - Includes the external SDRAM layout via `#include "solo6x10-offsets.h"`.
  - Macros encode field composition, e.g. `SOLO_P2M_*`, `SOLO_VI_*`, `SOLO_VE_*`, `SOLO_AUDIO_*`.
- Dependencies/integration:
  - Nearly every source file in the SOLO subtree consumes these definitions.
  - This header is the hardware ABI boundary for register programming.
- Risks:
  - A large fraction of the driver is built from these macros; a bad shift/mask here propagates everywhere.
  - Comments note undocumented or poorly documented bits, especially around DMA and video.
- Study notes:
  - Good starting point when tracing a register write from higher-level code back to hardware behavior.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-tw28.c`
- Purpose: detects and configures attached Techwell video/audio chips (`tw2815`, `tw2864`, `tw2865`) plus the SAA712x video encoder.
- Important symbols/config:
  - Large `*_template[]` tables hold NTSC/PAL register presets for each chip family.
  - `tw_readbyte()` / `tw_writebyte()` abstract the address-map difference between TW2815 and TW286x.
  - `tw2865_setup()`, `tw2864_setup()`, and `tw2815_setup()` patch templates for PAL/NTSC, channel count, IRQ/ALINK mode, and audio topology.
  - `saa712x_setup()` writes a fixed block of encoder registers for PAL or NTSC output.
  - Control helpers expose `V4L2_CID_*` brightness/contrast/hue/saturation/sharpness plus audio gain and video-status queries.
- Dependencies/integration:
  - Uses SOLO I2C adapters exclusively.
  - Feeds V4L2 control handling and ALSA mixer handling.
  - `solo_tw28_init()` is called during device initialization and video-standard changes.
- Risks:
  - Configuration is dominated by magic register tables; correctness is table-driven, not self-describing.
  - `tw_write_and_verify()` retries blindly and suppresses permanent write errors.
  - Detection logic depends on specific ID-register values.
- Study notes:
  - Chip mix is supported: the driver tracks bitmasks `tw2865`, `tw2864`, `tw2815` per 4-channel chip slot.
  - TW286x hue/brightness are treated as signed values offset by 128, unlike TW2815.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-tw28.h`
- Purpose: Techwell register-address macros and public interface for the `tw28` helper layer.
- Important symbols/config:
  - `TW_CHIP_OFFSET_ADDR(n)` maps chip index to I2C address.
  - Separate address macros exist for TW2815 and TW286x families, especially for AV status and audio gain/volume.
  - Declares initialization, V4L2 control, audio gain, and video-status helpers.
- Dependencies/integration:
  - Included by ALSA and V4L2 code plus `solo6x10-tw28.c`.
- Risks:
  - Callers must choose the correct macro family; the runtime abstraction sits in `tw28.c`, not here.
- Study notes:
  - This header is the narrow public contract for the otherwise table-heavy Techwell support.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-v4l2-enc.c`
- Purpose: per-channel V4L2 encoder capture nodes for MPEG4 (`6010`), H.264 (`6110`), and MJPEG.
- Important symbols/config:
  - `FRAME_BUF_SIZE` fixes userspace buffer size at 400 KiB.
  - `vop_6010_*` and `vop_6110_*` are codec headers copied into keyframes.
  - `solo_update_mode()` derives CIF vs D1 geometry, interlace state, bandwidth weight, MPEG/H.264 header template, and JPEG SOF0/DQT patching.
  - `solo_enc_on()` / `solo_enc_off()` program encoding registers and maintain `enc_bw_remain`.
  - `solo_send_desc()` builds scatter-gather P2M transfers from vb2 DMA-SG buffers, with explicit wrap handling for ring buffers.
  - Ring handling is split between `solo_enc_v4l2_isr()`, `solo_handle_ring()`, and `solo_ring_thread()`.
  - V4L2 controls cover image properties, GOP, QP, motion detection mode/thresholds/grid, and OSD text.
- Dependencies/integration:
  - Uses vb2 DMA-SG, V4L2 events, Techwell controls, motion helpers, OSD helpers, JPEG templates, and P2M DMA.
  - Reads encoder queue entries from hardware (`SOLO_VE_MPEG4_QUE`) and fetches `vop_header` into a shared coherent buffer.
- Risks:
  - “Extended” encoding support exists in the hardware model but is intentionally not exposed cleanly; comments call current approach wrong.
  - Descriptor handling assumes the 1-based `solo_p2m_desc` submission convention.
  - Buffer extraction uses aligned DMA sizes larger than logical payload; correctness depends on `buf_finish` prepending the right software header.
  - Bandwidth admission is a simple weight counter, not a full scheduler.
- Study notes:
  - For MJPEG, the hardware payload is copied first and the synthetic JPEG header is inserted later in `buf_finish()`.
  - Motion events are tied to delivered frame sequence numbers through `V4L2_EVENT_MOTION_DET`.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-v4l2.c`
- Purpose: live-display capture node for the currently selected display channel or multi-view composition.
- Important symbols/config:
  - Fixed capture format is `V4L2_PIX_FMT_UYVY`; geometry is based on `video_hsize` and doubled field count.
  - `solo_win_setup()` and helpers `solo_v4l2_ch_ext_4up()` / `_16up()` program display windows for single-channel, 4-up, or 16-up modes.
  - `erase_on()` / `erase_off()` blank frames during source switching to avoid torn content.
  - `solo_fillbuf()` copies a frame from display SDRAM via `solo_p2m_dma_t()` or synthesizes a blank image while erase is active.
  - Capture servicing is done by a display thread woken by `SOLO_IRQ_VIDEO_IN`.
- Dependencies/integration:
  - Uses vb2 DMA-contig, Techwell video-status reporting for `ENUM_INPUT`, and `solo_set_video_type()` for PAL/NTSC switching.
  - `solo_set_video_type()` reinitializes display, encoder, and Techwell chips, then updates all encoder mode headers.
- Risks:
  - Input switching spins in `while (erase_off(...))` loops.
  - Only one output format is supported; `s_fmt` rejects anything that diverges from current hardware layout.
  - Capture is of the display page, not a direct raw-input path.
- Study notes:
  - `old_write` tracks the hardware display page index; buffer delivery is page-change driven, not timer driven.
  - Extended inputs are synthetic multi-view layouts appended after physical camera inputs.

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10.h`
- Purpose: master header for SOLO6x10 device identity, shared structs, subsystem interfaces, and small MMIO helpers.
- Important symbols/config:
  - PCI IDs for Softlogic/Bluecherry variants and `SOLO_DEV_6010` / `SOLO_DEV_6110`.
  - Global constants for channel count, I2C adapters, encoder modes, motion-grid sizing, custom V4L2 CIDs, and default QP.
  - Core structs:
    - `struct solo_p2m_desc` / `struct solo_p2m_dev` for DMA.
    - `struct solo_vb2_buf` for queued video buffers.
    - `struct solo_enc_dev` for per-channel encoder nodes.
    - `struct solo_dev` as the global device object holding all subsystem state.
  - Inline helpers `solo_reg_read()`, `solo_reg_write()`, `solo_irq_on()`, `solo_irq_off()`.
- Dependencies/integration:
  - Central include for all SOLO sources; pulls in V4L2, PCI, I2C, GPIO, ALSA-related forward usage, and register definitions.
- Risks:
  - `struct solo_dev` is large and highly shared; lock discipline is distributed across many files.
  - The public prototypes expose many cross-subsystem entry points, so ordering and lifetime assumptions matter.
- Study notes:
  - `solo_reg_write()` forces a PCI config read afterward, acting as a posted-write flush.
  - `CHK_FLAGS(v, flags)` checks “all bits set,” not “any bit set.”

## `sources/bpf-next/drivers/media/pci/ttpci/Kconfig`
- Purpose: build-time menu for SAA7146-based “budget” DVB drivers.
- Important symbols/config:
  - `DVB_BUDGET_CORE` selects `VIDEO_SAA7146` and `TTPCI_EEPROM`.
  - `DVB_BUDGET`, `DVB_BUDGET_CI`, and `DVB_BUDGET_AV` are separate tristate drivers layered on the core.
  - Each option `select`s many frontend/tuner subdrivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.
  - `DVB_BUDGET_CI` depends on `RC_CORE`; `DVB_BUDGET_AV` depends on `VIDEO_DEV`.
- Dependencies/integration:
  - Determines which of `budget-core`, `budget`, `budget-ci`, and `budget-av` are built.
- Risks:
  - Heavy `select` usage makes frontend dependencies implicit rather than local to the `.c` files.
- Study notes:
  - This is the feature boundary between plain DVB cards, CI-capable cards, and analog-input cards.

## `sources/bpf-next/drivers/media/pci/ttpci/Makefile`
- Purpose: build rules for the TTPCI/SAA7146 budget DVB drivers.
- Important symbols/config:
  - Maps Kconfig symbols to objects: `budget-core.o`, `budget.o`, `budget-av.o`, `budget-ci.o`.
  - Adds include paths for DVB frontend, tuner, and common media headers.
- Dependencies/integration:
  - The extra `ccflags-y` explains why the driver can include many frontend headers without local relative paths.
- Risks:
  - Build depends on in-tree header layout under `drivers/media`.
- Study notes:
  - Minimal file, but it establishes that frontend coupling is compile-time, not modularized through local wrappers.

## `sources/bpf-next/drivers/media/pci/ttpci/budget-av.c`
- Purpose: driver for SAA7146-based “budget” DVB cards with analog video input and optionally CI support.
- Important symbols/config:
  - `struct budget_av` extends `struct budget` with analog-video state, CI state, and per-board frontend quirks.
  - CI support is implemented through DEBI transactions plus four GPIO lines; `ciintf_*` functions provide the `dvb_ca_en50221` hooks.
  - `saa7113_init()` / `saa7113_setinput()` configure the analog decoder and expose two V4L2 inputs (`Composite`, `S-Video`).
  - Large blocks of frontend/tuner config (`stv0299`, `tda1002x`, `tda1004x`, `stb0899`, `tda8261`, `tua6100`, etc.) are selected in `frontend_init()` by PCI subsystem ID.
  - `budget_av_attach()` initializes budget core, analog capture, MAC EEPROM readout, DVB frontend, and CI.
- Dependencies/integration:
  - Uses `budget.h` / TTPCI budget core, SAA7146 video-vv helpers, many DVB frontend drivers, and `dvb_ca_en50221`.
  - Analog capture and DVB transport live in the same driver object.
- Risks:
  - Hardware support is almost entirely a switch over subsystem IDs with hard-coded init tables and timing.
  - Several low-level I2C helpers ignore transfer failures; CI presence/removal also leans on timeout side effects.
  - CI reset toggles frontend power as well, so CAM handling and frontend stability are coupled.
- Study notes:
  - Three subsystems are intertwined here: DVB frontend attach, CI CAM transport, and analog capture input.
  - `budget_av_irq()` only forwards `MASK_10` to budget TS handling; CI logic is mostly polling/DEBI driven in this file.

## `sources/bpf-next/drivers/media/pci/ttpci/budget-ci.c`
- Purpose: driver for SAA7146-based “budget” DVB cards with Common Interface, plus MSP430-based IR on supported boards.
- Important symbols/config:
  - Module params `rc5_device` and `ir_debug` affect IR filtering/debug.
  - `struct budget_ci_ir` reconstructs RC5 device/command bytes from MSP430 DEBI reads; `msp430_ir_interrupt()` converts them into rc-core events.
  - CI transport uses fixed DEBI address windows (`DEBIADDR_CICONTROL`, `DEBIADDR_IO`, `DEBIADDR_ATTR`) and control bits like `CICONTROL_RESET`, `CICONTROL_ENABLETS`, `CICONTROL_CAMDETECT`.
  - `ciintf_init()` probes CI firmware version, decides whether IRQ-driven CAM change is supported, registers `dvb_ca_en50221`, and arms GPIO IRQs when possible.
  - `frontend_init()` attaches the proper frontend/tuner/LNB stack by subsystem ID, including DVB-S, DVB-C, DVB-T, and DVB-S2 variants.
- Dependencies/integration:
  - Uses `budget.h`, rc-core, `dvb_ca_en50221`, and a large frontend/tuner set (`stv0299`, `stv0297`, `tda1004x`, `stb0899`, `stb6100`, `lnbp21`, `tda827x`, etc.).
  - Shares SAA7146 IRQ space across TS, IR, and CI CAM notifications.
- Risks:
  - IR byte reconstruction explicitly acknowledges lost/reordered bytes; non-`full_rc5` mode emits incomplete scancodes.
  - CI behavior depends on firmware version (`0xa2` has no CAM IRQ support), so polling and IRQ paths both exist.
  - Frontend attach/reset code is board-specific and timing-sensitive, especially the STB0899 reset sequence.
- Study notes:
  - `budget_ci_irq()` is the central fan-out: IR on `MASK_06`, transport on `MASK_10`, CAM IRQ on `MASK_03`.
  - CI slot state is tracked as a small software state machine (`NONE`, `PRESENT`, `RESET`, `READY`) shared by polling and IRQ callbacks.
