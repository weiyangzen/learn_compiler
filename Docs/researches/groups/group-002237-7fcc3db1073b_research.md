## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-ctrls.c`
Central V4L2 control registry for the vivid test driver: it defines custom control IDs, `v4l2_ctrl_ops`, and `v4l2_ctrl_config` objects for generic test controls, video/capture/output state, radio, SDR, metadata, framebuffer, streaming error injection, and touch. `vivid_create_controls()` is the integration hub: it initializes per-function control handlers, conditionally instantiates controls from feature flags (`show_ccs_cap`, `show_ccs_out`, `no_error_inj`, `has_sdtv`, HDMI presence), clusters related controls, then merges handlers into each `video_device`’s `ctrl_handler`; `vivid_free_controls()` tears them down. Key dependencies are V4L2 ctrl core, test-pattern generator helpers (`tpg_*`), framebuffer helpers, VB2 queues, CEC, and global HDMI/S-Video routing/workqueue state. Main risks are the size and breadth of the switch-based state mutations, mixed locking around global routing skip masks/workqueues, and the deliberate error-injection/disconnect controls that intentionally destabilize later behavior.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-ctrls.h`
Small public interface for the control subsystem: it exposes `enum vivid_hw_seek_modes` and the `vivid_create_controls()` / `vivid_free_controls()` lifecycle hooks. This header is the dependency bridge for radio seek capability reporting and for all device bring-up paths that need control handlers.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-cap.c`
Shared capture-side execution engine for video, VBI, and metadata streaming. It contains the nontrivial loopback data path: rectangle precomputation, plane address calculation, coarse Bresenham-style scaling, optional framebuffer/OSD blending, test-pattern fallback, per-frame OSD text generation, frame-period calculation, and the `vivid_thread_vid_cap()` scheduler that drives `vivid_thread_vid_cap_tick()`. Integration points are wide: VB2 active queues, request API, control handlers, capture timestamps, loopback from output devices, VBI/meta fill helpers, and TPG state. Risks/study notes: timestamps are assigned after `vb2_buffer_done()`, loopback intentionally falls back to a noise frame if cross-instance locking fails, and the copy/blend geometry path is complex enough that crop/compose/overlay interactions are the main area to trace carefully.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-cap.h`
Public prototypes for the shared capture thread start/stop helpers used by video, VBI, and metadata capture queue ops. This file’s role is purely orchestration API surface.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-out.c`
Shared output-side scheduler for video, VBI, and metadata output queues. `vivid_thread_vid_out()` computes output pacing from `timeperframe_vid_out`, maintains sequence counters and time wrapping, while `vivid_thread_vid_out_tick()` dequeues buffers, applies request state, processes sliced VBI or metadata, timestamps/completes buffers, and intentionally leaves one video buffer queued to support video loopback. Dependencies include VB2, V4L2 request/ctrl APIs, VBI/meta helpers, and output-side control grabbing. Main risk is that one thread/services three queue types and one-buffer retention is semantic, so ordering bugs affect loopback correctness.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-out.h`
Declares the shared output thread start/stop helpers. It is the public hook used by video/VBI/meta output queue implementations.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-touch.c`
Dedicated touch-capture scheduler patterned after the video capture thread: it drains `touch_cap_active`, applies request state, calls `vivid_fillbuff_tch()`, timestamps/completes the buffer, and paces streaming from `timeperframe_tch_cap`. Its dependencies are narrow (`vivid-touch-cap`, VB2, control requests, device mutex/spinlock), but the visible copy/paste risks are notable: `dropped_bufs` is unused, the resync branch clears `dev->cap_seq_resync` instead of `touch_cap_seq_resync`, the long-jiffies reset updates `cap_seq_offset` instead of `touch_cap_seq_offset`, and timestamp assignment also happens after `vb2_buffer_done()`.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-touch.h`
Public touch-thread prototypes, but the header guard is `_VIVID_KTHREAD_CAP_H_`, not touch-specific. That creates a real include-guard collision with `vivid-kthread-cap.h`, so include order can suppress one header’s declarations.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-meta-cap.c`
Implements webcam-only metadata capture using `V4L2_META_FMT_UVC`: VB2 queue setup/prepare/queue/start/stop hooks, format enumeration/get ioctls, and `vivid_meta_cap_fillbuff()`. Streaming is delegated to the shared capture thread, which treats metadata capture like another queue alongside video/VBI; the payload struct is fixed-size and filled with timestamps, SOF, flags, and optional PTS/SCR fields. Dependencies are VB2, V4L2 meta format ABI, Linux UVC metadata flags, and `vivid-kthread-cap`. Visible risk: `vivid_meta_cap_fillbuff()` writes multi-byte PTS/SCR values via `meta->buf[0]` / `meta->buf[buf_off]` byte lvalues while debug code reads them back as `__u32 *`, which strongly suggests truncation/packing ambiguity.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-meta-cap.h`
Defines the packed ABI payload `struct vivid_uvc_meta_buf`, the 10 ns clock unit constant, and declares fill/ioctl/qops symbols. This header is the binary contract for metadata capture buffers.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-meta-out.c`
Implements webcam-only metadata output with `V4L2_META_FMT_VIVID`. Queue management mirrors metadata capture but uses the shared output thread; `vivid_meta_out_process()` interprets the incoming struct as brightness/contrast/saturation/hue and pushes those values into live V4L2 controls, effectively using metadata output as a control side channel that changes image state. Dependencies are VB2, output thread helpers, and capture-side user controls. Main risk is asynchronous control mutation from buffer contents with no semantic validation beyond fixed struct size.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-meta-out.h`
Defines the metadata output ABI struct (`brightness`, `contrast`, `saturation`, `hue`) and declares processing/ioctl/qops symbols. It also declares `vidioc_s_fmt_meta_out()`, but that implementation is not present in this prompt subset.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-osd.c`
Framebuffer/OSD support for overlay testing. It allocates a fixed 720x576x16bpp backing store, registers a minimal `fb_info`, exposes `vivid_fb_clear()` and `vivid_fb_green_bits()`, and supplies lightweight `fb_ops` for mode validation, palette updates, pan/display, blanking, and `FBIOGET_VBLANK`; the clear path paints a 16-color tiled test pattern in RGB555 or RGB565. Dependencies include Linux fbdev, framebuffer registration, and the capture loopback/overlay path that reads `video_vbase`. Study note: this is intentionally a test-driver framebuffer, so things like `virt_to_phys()` and simplified blanking/vblank semantics are emulation rather than hardware-faithful behavior.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-osd.h`
Compile-time wrapper around OSD support. With `CONFIG_VIDEO_VIVID_OSD` it exposes real framebuffer helpers; otherwise it provides stubs (`vivid_fb_init()` returns `-ENODEV`, others no-op/default), keeping the rest of the driver source buildable without fbdev support.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-radio-common.c`
Shared radio RX/TX support: band tables for AM/FM/SW, frequency get/set helpers, signal-quality estimation, and RDS generator initialization. `vivid_radio_s_frequency()` clamps a requested frequency into the appropriate band, then recomputes signal quality and reinitializes RDS state; `vivid_radio_rds_init()` either mirrors TX controls into RX-looped RDS or synthesizes defaults with `vivid_rds_gen_fill()` / `vivid_rds_generate()`. Dependencies are V4L2 tuner ABI, RDS generator code, and live control objects. The main coupling/risk is that RX behavior depends heavily on current TX frequency/subchannels and whether loopback or alternate-text mode is active.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-radio-common.h`
Defines radio frequency ranges, band indices, shared band-table declaration, and public frequency/RDS-init helpers. These constants drive both ABI validation and signal-quality calculations across RX and TX code.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-radio-rx.c`
Implements radio receiver read/poll/tuner/seek paths. `vivid_radio_rx_read()` provides block-I/O RDS with single-owner semantics, timing-based block release, alternate-text regeneration, and random corruption/drop behavior derived from signal quality; tuner capabilities in `vivid_radio_rx_g_tuner()` are synthesized from live controls and current receive conditions. Dependencies are `vivid-radio-common`, `vivid-rds-gen`, V4L2 tuner/RDS ABI, and the device mutex. Visible risk: `vivid_radio_rx_s_hw_freq_seek()` validates bounds and computes the next channel, but in the shown code it never writes the new frequency back to device state.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-radio-rx.h`
Public prototypes for radio RX file operations and tuner/frequency ioctls. It is just the exported surface for receiver registration code.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-radio-tx.c`
Implements radio transmitter block-I/O RDS write/poll plus modulator get/set. `vivid_radio_tx_write()` enforces single-owner access, rate-limits writes based on simulated RDS block time, and when loopback is active copies valid transmitted blocks into the shared RDS generator buffer used by the receiver path. Dependencies are V4L2 RDS and modulator ABI plus shared radio state. Risk is mostly semantic: block-I/O mode bypasses higher-level control validation and only matters when TX RDS subchannels/loopback are enabled.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-radio-tx.h`
Declares TX write/poll and modulator ioctl helpers. This is the narrow public API for the transmitter node.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-rds-gen.c`
Pure RDS content generator. `vivid_rds_generate()` expands high-level station metadata into a repeating 57-group schedule containing PS name groups (0B), radiotext groups (2A), a clock-time group (4A), and filler groups (15B); `vivid_rds_gen_fill()` seeds default PI/PTY/text fields from frequency and RBDS-vs-RDS mode. Dependencies are only time/date helpers and V4L2 RDS block constants, so this file is the radio-side data-plane encoder. Study note: the block layout and timing constants here determine what RX/TX block-I/O clients observe.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-rds-gen.h`
Defines RDS generator dimensions/timing (`57` groups, `4` blocks/group, ~5 seconds total) and the `struct vivid_rds_gen` state that stores both expanded block data and higher-level station metadata. This is the core ABI/state definition shared by radio RX/TX/common code.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-sdr-cap.c`
Implements SDR capture queue ops, thread scheduling, tuner/frequency ioctls, format negotiation, and IQ sample synthesis. The worker thread paces buffers from `sdr_adc_freq` and `SDR_CAP_SAMPLES_PER_BUF`; `vivid_sdr_cap_process()` generates an FM-modulated 1 kHz tone using fixed-point trig and `dev->sdr_fm_deviation`, outputting either unsigned or signed 8-bit complex samples (`V4L2_SDR_FMT_CU8` / `CS8`). Dependencies include VB2, kthreads, fixed-point math helpers, and the SDR deviation control defined in `vivid-ctrls.c`. Study notes: queue allocation always uses the maximum one-plane size while active `buffersize` is negotiated separately, and ADC frequency changes during streaming rely on `sdr_cap_seq_resync`.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-sdr-cap.h`
Public SDR ioctls, processing function, and queue-ops declaration. This header is the integration surface between generic device registration code and the SDR-specific data path.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-touch-cap.c`
Implements touch capture queue ops and touch-specific ioctls for format, input, and stream parameters, plus the synthetic touch/pressure generator. `vivid_fillbuff_tch()` produces a 21x12 `V4L2_TCH_FMT_DELTA_TD16` frame with baseline noise and sequence-driven gesture patterns (single/double/triple tap, left-to-right move, zoom in/out, palm press, 4x4 multi-press), using `tch_pat_random` to keep each gesture instance deterministic across its short sequence. Dependencies are the touch thread helper, VB2, and common format-conversion helpers. Risk/study point: touch semantics depend directly on frame cadence (`TCH_SEQ_COUNT`, `TCH_PATTERN_COUNT`), so scheduler/resync issues alter the apparent gesture stream.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-touch-cap.h`
Defines the touch ABI constants (sensor size, pressure thresholds, gesture cadence), gesture enum, queue-ops declaration, and public ioctl/fill helpers. This header captures the test-device geometry and pattern vocabulary used by touch capture.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vbi-cap.c`
VBI capture implementation for both raw and sliced modes. It defines queue setup/prepare/queue/start/stop hooks, raw/sliced format ioctls, `vivid_fill_service_lines()`, and the actual raw/sliced buffer fill functions that use `vivid_vbi_gen`; in loopback mode it overlays captured WSS/closed-caption data from VBI output state, otherwise it synthesizes WSS from current TPG aspect ratio for 625/50 inputs. Dependencies are the shared capture thread, VBI generator, VB2, and current analog-standard state. Main risks are mode sensitivity to current standard/interlace flag and the amount of stateful behavior hidden behind loopback.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vbi-cap.h`
Public prototypes for VBI capture processing, sliced/raw format ioctls, service-line filling, and the shared queue-ops object. It is also the cross-link header used by VBI output code for sliced-output processing declarations.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vbi-gen.c`
Low-level VBI signal generator. It can convert sliced WSS, Teletext, and closed-caption packets into raw greyscale line samples (`vivid_vbi_gen_raw()`), and it can synthesize the logical sliced packets themselves (`vivid_vbi_gen_sliced()`), including canned CC text, Teletext rows, WSS aspect bits, and a time-of-day packet with parity/Hamming encoding. Dependencies are bit/parity helpers, time/date helpers, and V4L2 sliced-VBI structs. Study note: this file contains the actual on-wire encoding logic and timing assumptions, so it is the main place to study if a compliance test cares about raw VBI waveform content.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vbi-gen.h`
Defines `struct vivid_vbi_gen_data` as 25 sliced packets plus a 16-byte time-of-day packet and declares raw/sliced generation helpers. This is the shared state container between VBI capture code and the encoder.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vbi-out.c`
VBI output-side queue ops and raw/sliced format ioctls. Streaming is handled by the shared output thread; for sliced VBI output, `vivid_sliced_vbi_out_process()` scans incoming packets and stores WSS/closed-caption state in `vivid_dev` so capture loopback can inject it later, while stop-streaming clears the remembered WSS/CC flags. Dependencies are VB2, output thread helpers, and VBI capture helpers for shared service-line formatting. Study note: only sliced output is semantically decoded here; raw VBI output is timed and queued but not interpreted in this file.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vbi-out.h`
Public VBI output processing/ioctl prototypes and the queue-ops declaration. It is the narrow exported interface for analog-output VBI support.
