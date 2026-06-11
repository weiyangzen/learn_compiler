# Research: sources/bpf-next/drivers/media/pci/saa7164/saa7164-encoder.c

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-encoder.c`
- Purpose: V4L2 MPEG encoder interface for analog capture ports, including controls, tuner/input routing, streaming lifecycle, and `read()`-based delivery.
- Important symbols/configuration:
  - Bitrate limits: `ENCODER_MIN_BITRATE`, `ENCODER_MAX_BITRATE`, `ENCODER_DEF_BITRATE`.
  - `SAA7164_SIZEIMAGE` is a dummy non-zero V4L2 `sizeimage` because the driver only supports `read()`, not streaming I/O.
  - `saa7164_encoder_configure()` syncs cached port state into `encoder_params` and configures DIF/audio through firmware APIs.
  - Dynamic buffer allocation in `saa7164_encoder_buffers_alloc()` depends on `stream_type`: TS uses 188x312, PS uses 128x256.
  - File ops use per-open `struct saa7164_encoder_fh`; first active reader triggers hardware start.
  - V4L2 controls populate `encoder_params` and some immediately push hardware changes.
- Dependencies:
  - V4L2 core, controls, tuner API, DVB frontend tuner ops for analog frequency tuning, and local API/buffer helpers.
- Integration role:
  - Creates `/dev/video*` MPEG nodes for encoder ports; data path is DMA buffer -> deferred work clone into software queue -> user `read()`/`poll()`.
  - Shares analog tuner state with the corresponding TS port in `saa7164_s_frequency()`.
- Risks:
  - `saa7164_encoder_buffers_alloc()` ignores failure of user-buffer allocations after hard buffers are allocated; queue depth may silently shrink.
  - `fops_poll()` checks `list_buf_used` without `dmaqueue_lock`.
  - `read()`/`poll()` start streaming with a fixed `msleep(200)` warmup, which is simple but latency-prone.
  - `stream_type` control changes cached parameters, but there is no visible guard against changing format mid-stream.
- Study notes:
  - Trace `saa7164_api_set_encoder()` / `get_encoder()` to map V4L2 controls to firmware command payloads.
  - Compare with `saa7164-vbi.c`; both reuse the same soft-buffer queue pattern.
