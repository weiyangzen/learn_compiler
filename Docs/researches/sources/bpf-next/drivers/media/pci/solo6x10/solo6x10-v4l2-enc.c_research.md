# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-v4l2-enc.c

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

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
