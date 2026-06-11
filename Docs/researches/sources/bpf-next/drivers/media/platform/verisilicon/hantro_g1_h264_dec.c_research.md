# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_g1_h264_dec.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_g1_h264_dec.c`
G1 H.264 stateless decoder register programming for one frame/field.

- Purpose:
  - Translates prepared H.264 controls/DPB/reflists into G1 register state and starts decode.
- Important symbols:
  - `set_params()`: programs core H.264 syntax/state registers from SPS/PPS/decode params.
  - `set_ref()`: writes DPB valid/long-term bitmaps, picture numbers, B/P reflists, and reference buffer addresses.
  - `set_buffers()`: sets bitstream, output, optional DMV buffer, and auxiliary QTABLE/CABAC/POC buffer.
  - `hantro_g1_h264_dec_run()`: calls generic H.264 preparation, configures registers, ends prepare phase, then starts decoding.
- Dependencies:
  - Precomputed control state in `ctx->h264_dec` from `hantro_h264_dec_prepare_run()`.
  - G1 register macros and buffer/address helpers from shared headers.
- Integration role:
  - Hardware-facing half of H.264 decode; the policy/data-preparation half lives in `hantro_h264.c`.
- Risks:
  - Bottom-field output addressing uses line offset based on aligned width; field handling is subtle and easy to regress.
  - DMV offset calculation depends on profile/chroma format and field mode; wrong sizing corrupts appended MV area.
- Study notes:
  - Register writes are almost entirely “relaxed” until the final start write, matching the driver’s batching style.
