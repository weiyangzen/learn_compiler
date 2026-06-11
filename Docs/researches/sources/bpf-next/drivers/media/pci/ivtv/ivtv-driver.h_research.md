# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-driver.h

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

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
