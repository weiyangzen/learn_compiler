# Research: sources/bpf-next/drivers/media/pci/tw5864/tw5864-video.c

Source group: `group-002176-c2606fb14a47`
Grouped report: `Docs/researches/groups/group-002176-c2606fb14a47_research.md`

## `sources/bpf-next/drivers/media/pci/tw5864/tw5864-video.c`
- Purpose: V4L2 capture path, encoder programming, buffer management, frame completion, motion-detection events, and per-input device registration for TW5864.
- Important symbols/config: large static hardware tables (`forward_quantization_table`, `inverse_quantization_table`, `encoder_vlc_lookup_table`, lambda tables); queue ops (`tw5864_queue_setup`, `tw5864_buf_queue`, streaming start/stop); control handler `tw5864_s_ctrl`; input enable/disable and `tw5864_request_encoded_frame`; frame worker `tw5864_handle_frame_work`; header prep `tw5864_prepare_frame_headers`.
- Dependencies: vb2 DMA-contig, V4L2 ioctls/controls/events, TW5864 MMIO/indirect register helpers, H.264 header helpers, coherent DMA buffers allocated in `tw5864_video_init`.
- Integration role: owns the user-facing `/dev/video*` nodes, configures per-channel capture geometry and rate control, turns hardware VLC/MV DMA buffers into H.264 byte streams, and emits motion-detection events on P-frames.
- Risks: `tw5864_video_input_init` programs auto-detect registers with `video_nr` instead of the channel index, which is suspicious because those macros are channel-addressed; `tw5864_encoder_tables_upload` writes both forward and inverse quantization tables to the same `TW5864_QUAN_TAB` address range, so the second loop overwrites the first; `enable_input` hard-codes `input->resolution = D1`, making other resolution branches dead in the visible path; ADV_DEBUG indirect register handlers pass the mapped `reg->reg` value to `tw_indir_*`, not the stripped indirect address.
- Study notes: the output stream is assembled as `software SPS/PPS/slice header + hardware VLC payload with start-code emulation prevention`. Motion detection is not using documented chip-side MD blocks here; it derives a heuristic metric from motion-vector DMA data.
