## `sources/bpf-next/drivers/media/spi/gs1662.c`
- Purpose: SPI V4L2 subdevice driver for the Gennum `gs1662` HD/SD-SDI serializer; exposes DV timings query/selection and stream enable via `v4l2_subdev_ops`.
- Key symbols: `struct gs`, `fmt_cap`, `reg_fmt`, `gs_read_register()`, `gs_write_register()`, `gs_query_dv_timings()`, `gs_s_stream()`, `gs_probe()`. Depends on SPI core plus V4L2 subdev/pad/video ops.
- Integration/risk/study notes: format selection is cached in `current_timings` and only written when streaming starts; probe hardcodes SPI mode/word size and writes register `0x0 = 0x300`; several register reads/writes ignore return codes, and `gs_g_input_status()` ORs into `*status` without clearing it first.

## `sources/bpf-next/drivers/media/test-drivers/Kconfig`
- Purpose: top-level Kconfig menu for media test drivers, split into V4L and DVB test-driver groups.
- Key symbols: `V4L_TEST_DRIVERS`, `VIDEO_VIM2M`, `DVB_TEST_DRIVERS`; `source` lines delegate to `vicodec`, `vimc`, `vivid`, `visl`, and `vidtv`.
- Integration/risk/study notes: `VIDEO_VIM2M` selects mem2mem/media-controller helpers; `DVB_TEST_DRIVERS` gates `vidtv` behind `DVB_CORE && MEDIA_SUPPORT && I2C`. Low logic risk; main study point is feature gating and submenu structure.

## `sources/bpf-next/drivers/media/test-drivers/Makefile`
- Purpose: build manifest for media test-driver objects/directories.
- Key symbols: `obj-$(CONFIG_...)` entries for `vidtv/`, `vicodec/`, `vim2m.o`, `vimc/`, `vivid/`, `visl/`.
- Integration/risk/study notes: alphabetical ordering is explicitly required; this file is the bridge from Kconfig symbols to actual object inclusion.

## `sources/bpf-next/drivers/media/test-drivers/vicodec/Kconfig`
- Purpose: defines the `VIDEO_VICODEC` virtual codec driver option.
- Key symbols: `config VIDEO_VICODEC`, selects `VIDEOBUF2_VMALLOC`, `V4L2_MEM2MEM_DEV`, `MEDIA_CONTROLLER`.
- Integration/risk/study notes: intended as a codec-oriented counterpart to `vim2m`; no complex logic here, but the selects show the driver is built around vb2 vmalloc and V4L2 mem2mem infrastructure.

## `sources/bpf-next/drivers/media/test-drivers/vicodec/Makefile`
- Purpose: links the vicodec module from codec core plus FWHT helpers.
- Key symbols: `vicodec-objs := vicodec-core.o codec-fwht.o codec-v4l2-fwht.o`.
- Integration/risk/study notes: clear split between transport/device layer (`vicodec-core`) and codec implementation/frontend (`codec-fwht*`).

## `sources/bpf-next/drivers/media/test-drivers/vicodec/codec-fwht.c`
- Purpose: core FWHT codec implementation: block transform, quantization, RLE, plane/frame encode/decode.
- Key symbols: `rlc()/derlc()`, `fwht()/fwht16()/ifwht()`, `quantize_*`, `dequantize_*`, `encode_plane()`, `decode_plane()`, `fwht_encode_frame()`, `fwht_decode_frame()`, plus `zigzag`, `quant_table`, `quant_table_p`.
- Integration/risk/study notes: operates on `struct fwht_raw_frame`/`fwht_cframe` from `codec-fwht.h` and is format-agnostic at plane level; callers must supply padded coded dimensions/strides; visible risk points include uncompressed decode path ignoring `dst_step` in `decode_plane()`, and the compression path’s duplicate-block packing plus fallback-to-raw path being fairly intricate and easy to break.

## `sources/bpf-next/drivers/media/test-drivers/vicodec/codec-fwht.h`
- Purpose: shared ABI for the internal FWHT codec stream/header and in-memory frame structures.
- Key symbols: `FWHT_MAGIC1`, `FWHT_MAGIC2`, `vic_round_dim()`, `struct fwht_cframe_hdr`, `struct fwht_cframe`, `struct fwht_raw_frame`, frame flag bits such as `FWHT_FRAME_PCODED` and `FWHT_*_UNENCODED`.
- Integration/risk/study notes: documents the compressed format layout and endian rules; this is the contract between vicodec frontend code and the codec core, and effectively part of the visible binary format.

## `sources/bpf-next/drivers/media/test-drivers/vicodec/codec-v4l2-fwht.c`
- Purpose: V4L2-facing wrapper that maps V4L2 pixel formats and stream headers onto the raw FWHT codec.
- Key symbols: `v4l2_fwht_pixfmts[]`, `prepare_raw_frame()`, `v4l2_fwht_encode()`, `v4l2_fwht_decode()`, lookup helpers `v4l2_fwht_find_pixfmt()` / `find_nth_fmt()`.
- Integration/risk/study notes: translates packed/planar RGB/YUV/HSV layouts into `fwht_raw_frame` component pointers and populates `fwht_cframe_hdr`; decode path validates magic/version/dimensions exactly and does not handle resolution changes itself; layout pointer math is central study material because encoder/decoder correctness depends on it.

## `sources/bpf-next/drivers/media/test-drivers/vicodec/codec-v4l2-fwht.h`
- Purpose: public-ish interface between `vicodec-core.c` and the FWHT V4L2 wrapper.
- Key symbols: `struct v4l2_fwht_pixfmt_info`, `struct v4l2_fwht_state`, encode/decode prototypes, format lookup helpers.
- Integration/risk/study notes: state bundles negotiated geometry, colorspace metadata, GOP/QP controls, ref-frame storage, parsed header, and compressed-frame buffer; this header is the main glue between queue negotiation and codec execution.

## `sources/bpf-next/drivers/media/test-drivers/vicodec/vicodec-core.c`
- Purpose: full virtual mem2mem codec device; registers three video nodes (`stateful-encoder`, `stateful-decoder`, `stateless-decoder`) and drives FWHT encode/decode over vb2 buffers.
- Key symbols: `struct vicodec_ctx`, `struct vicodec_q_data`, `device_process()`, `job_ready()`, `device_run()`, format ioctls, vb2 ops, request validation, streaming setup/teardown, `register_instance()`, `vicodec_probe()`.
- Integration/risk/study notes: deeply tied to V4L2 mem2mem, vb2-vmalloc, control framework, media requests, and FWHT helpers; stateful decoder has bytestream scanning/resolution-change handling via `get_next_header()` and `SOURCE_CHANGE` events, while stateless decode requires request-supplied FWHT params; study the queue/state machine carefully because header scanning, partial-frame assembly, ref-frame management, and dynamic-resolution restarts are the highest-risk areas.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/Kconfig`
- Purpose: defines the `DVB_VIDTV` virtual DVB test driver option.
- Key symbols: `config DVB_VIDTV`, depends on `DVB_CORE && MEDIA_SUPPORT && I2C`, selects `CRC32`.
- Integration/risk/study notes: this driver lives in the DVB/media test space, not V4L; `CRC32` likely supports PSI/TS generation in other vidtv sources.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/Makefile`
- Purpose: builds the vidtv virtual tuner, demod, and bridge modules.
- Key symbols: split object groups `dvb-vidtv-tuner-objs`, `dvb-vidtv-demod-objs`, `dvb-vidtv-bridge-objs`.
- Integration/risk/study notes: `dvb-vidtv-bridge` aggregates most TS/PSI/mux/channel logic; tuner and demod are separate I2C-style modules loaded by the bridge.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_bridge.c`
- Purpose: top-level DVB bridge/platform driver that creates adapter, fake I2C bus, demod+tuner children, demux, and TS streaming path from mux to DVB core.
- Key symbols: module params for SNR/lock/tuning/mux behavior, `vidtv_start_streaming()`, `vidtv_start_feed()/stop_feed()`, `vidtv_bridge_dvb_init()`, fake I2C algorithm, `vidtv_bridge_probe()/remove()`.
- Integration/risk/study notes: integrates DVB adapter/demux/dmxdev/media-device plus `vidtv_mux`; only `fe[0]` is streamed; visible risks include `mux_buf_sz_pkts` help saying “multiples of 188 bytes” while `vidtv_start_streaming()` assigns it directly without multiplying, missing `i2c_del_adapter()` in normal remove, and probe error paths after partial init not obviously unwinding all registered DVB resources.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_bridge.h`
- Purpose: shared bridge-state definition for vidtv.
- Key symbols: `NUM_FE`, `VIDTV_PDEV_NAME`, `struct vidtv_dvb` with frontend, adapter, demux, I2C clients, mux, media-device, feed count/lock, streaming flag.
- Integration/risk/study notes: this struct is the hub joining bridge, demod, tuner, and mux code; comment notes one-frontend limitation. Minor visible issue: include guard ends with typo comment `VIDTV_BRIDG_H`.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_channel.c`
- Purpose: builds hardcoded logical channels and synthesizes PSI tables (PAT/PMT/SDT/NIT/EIT) from them.
- Key symbols: `vidtv_channel_s302m_init()`, `vidtv_channel_*_cat_into_new()` helpers, `vidtv_channel_pmt_match_sections()`, `vidtv_channel_build_service_list()`, `vidtv_channel_si_init()`, `vidtv_channels_init()/destroy()`.
- Integration/risk/study notes: depends on PSI builders, mux state, and the `s302m` encoder; study the ownership model because the code clones descriptor/program/service trees extensively; visible logic risks include `vidtv_channel_build_service_list()` walking `desc` without resetting it per service and checking `s->descriptor->type` instead of `desc->type`, and `vidtv_channel_pmt_match_sections()` not resetting `head/tail` per channel, which can cross-contaminate PMT stream lists.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_channel.h`
- Purpose: declares the `vidtv_channel` abstraction and channel/PSI init APIs.
- Key symbols: `struct vidtv_channel` fields for service/program/streams/encoders/events linkage, `vidtv_channel_si_init()`, `vidtv_channels_init()`, `vidtv_channel_s302m_init()`.
- Integration/risk/study notes: channel objects are the source-of-truth model used by the mux to derive PSI and encoder lists; good study entry point before reading `vidtv_channel.c` and `vidtv_mux.c`.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_common.c`
- Purpose: bounds-checked wrappers around `memcpy`/`memset` for TS/PSI buffer generation.
- Key symbols: `vidtv_memcpy()`, `vidtv_memset()`, `pr_err_ratelimited` overflow reporting.
- Integration/risk/study notes: many writer functions rely on these wrappers instead of raw memory ops to avoid silently overrunning mux buffers; on overflow they write nothing and return `0`, so callers must propagate short writes correctly.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_common.h`
- Purpose: tiny shared constants/util declarations for vidtv timing and safe writes.
- Key symbols: `CLOCK_UNIT_90KHZ`, `CLOCK_UNIT_27MHZ`, `VIDTV_SLEEP_USECS`, `VIDTV_MAX_SLEEP_USECS`, wrapper prototypes.
- Integration/risk/study notes: timing constants are reused by mux/PES/TS code; this header is foundational but intentionally minimal.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_demod.c`
- Purpose: fake DVB demodulator implementing frontend ops, signal/lock simulation, and simple quality-stat reporting.
- Key symbols: CNR lookup tables by delivery system, `vidtv_match_cnr_s()`, `vidtv_demod_read_status()`, `vidtv_demod_set_frontend()`, `vidtv_demod_ops`, I2C driver probe/remove.
- Integration/risk/study notes: depends on tuner ops for RF strength and on `vidtv_demod_config` probabilities passed through platform data; several satellite control ops are stubbed; visible oddities include probe using a `struct vidtv_tuner_config *` name while copying into `state->config`, and `read_signal_strength()` returning `.uvalue` even though stats are updated via signed dB `.svalue`.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_demod.h`
- Purpose: defines demod config/state and the CNR-threshold mapping structure.
- Key symbols: `struct vidtv_demod_cnr_to_qual_s`, `struct vidtv_demod_config`, `struct vidtv_demod_state`.
- Integration/risk/study notes: the state holds both DVB frontend object and simulated lock/SNR state; bridge code fills the config before probing the demod module.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_encoder.h`
- Purpose: generic encoder abstraction used by vidtv channels/mux to source elementary-stream access units.
- Key symbols: `enum vidtv_encoder_id`, `struct vidtv_access_unit`, `enum musical_notes`, `struct vidtv_encoder` with callbacks `encode`, `clear`, `destroy`, timestamps, ES PID, stream ID.
- Integration/risk/study notes: this is intentionally polymorphic and is consumed mainly by mux/channel code; the callback/linked-list design is a study target for how vidtv can add more encoder types later.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_mux.c`
- Purpose: MPEG-TS muxer: schedules PCR/SI emission, polls encoders, PES-packetizes access units, pads with null packets, and pushes packets to the bridge callback.
- Key symbols: PID-context hash helpers, `vidtv_mux_push_si()`, `vidtv_mux_push_pcr()`, `vidtv_mux_packetize_access_units()`, `vidtv_mux_poll_encoders()`, `vidtv_mux_tick()`, `vidtv_mux_init()/destroy()`.
- Integration/risk/study notes: depends on PSI writers, PES packetizer, channel model, encoder callbacks, and DVB frontend stats; visible high-risk bug: `vidtv_mux_packetize_access_units()` already advances `m->mux_buf_offset`, but `vidtv_mux_poll_encoders()` adds `au_nbytes` to `m->mux_buf_offset` again, causing double advancement; also PMT PID-context creation inside the PAT loop ignores allocation failure.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_mux.h`
- Purpose: declares mux timing/state/PID-context structures and init/start/stop APIs.
- Key symbols: `struct vidtv_mux_timing`, `struct vidtv_mux_si`, `struct vidtv_mux_pid_ctx`, `struct vidtv_mux`, `struct vidtv_mux_init_args`.
- Integration/risk/study notes: clarifies ownership of PSI tables, mux buffer, per-PID continuity counters, and workqueue-based streaming loop; this header is the main architectural map for vidtv’s TS generator.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_pes.c`
- Purpose: wraps encoder access units in PES headers and fragments them into MPEG-TS packets, optionally inserting PCR and stuffing.
- Key symbols: `vidtv_pes_h_get_len()`, `vidtv_pes_write_pts_dts()`, `vidtv_pes_write_h()`, `vidtv_pes_write_ts_h()`, `vidtv_pes_write_into()`, `PRIVATE_STREAM_1_ID`.
- Integration/risk/study notes: depends on `vidtv_common` safe writers and TS helpers; `S302M` is special-cased to `private_stream_1`; visible risk: `pes_header.length` is always set from AU size even though the header comment says values above `65536` should become zero, so very large PES payloads are not handled per the stated rule.

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_pes.h`
- Purpose: data structures and argument structs for PES-header/TS-packet generation.
- Key symbols: `PES_MAX_LEN`, `PES_START_CODE_PREFIX`, packed structs for optional PTS/DTS fields and PES headers, `struct pes_*_write_args`, `vidtv_pes_write_into()`.
- Integration/risk/study notes: effectively the local ABI between mux code and PES writer; comments are useful because they define how stream IDs, timestamps, stuffing, and PCR arguments are expected to be passed.
