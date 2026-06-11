# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_g1_vp8_dec.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_g1_vp8_dec.c`
G1 VP8 stateless decoder backend with segmented filter/quant/DCT-partition setup.

- Purpose:
  - Programs VP8 frame controls, partition layout, reference buffers, probability tables, and starts decode.
- Important symbols:
  - Static `struct hantro_reg` tables describe scattered bitfields for DCT base/start bits, loop-filter levels, quantizers, reference adjustments, and filter taps.
  - `cfg_lf()`, `cfg_qp()`, `cfg_parts()`, `cfg_tap()`, `cfg_ref()`, `cfg_buffers()` split the programming by VP8 syntax area.
  - `hantro_g1_vp8_dec_run()` performs request/control setup, keyframe segment-map reset, probability update, register programming, and start.
- Dependencies:
  - VP8 probability-table update helper `hantro_vp8_prob_update()`.
  - Segment-map/probability aux buffers from VP8 init code declared in `hantro_hw.h`.
- Integration role:
  - G1 implementation of stateless VP8 decode.
- Risks:
  - `cfg_parts()` does nontrivial bit/byte/64-bit-alignment math for macroblock and DCT partitions; this is a high-risk parsing/programming boundary.
  - Missing references fall back to the current destination buffer, which keeps hardware progressing but can hide userspace reference-tracking bugs.
- Study notes:
  - The file shows a mixed style: descriptor-based field updates for scattered fields, raw writes for full registers.
