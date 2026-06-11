# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_g2_hevc_dec.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_g2_hevc_dec.c`
G2 HEVC stateless decoder backend.

- Purpose:
  - Converts HEVC SPS/PPS/decode-params/scaling/tile metadata into G2 register state, reference picture tables, and aux-memory layouts.
- Important symbols:
  - `prepare_tile_info_buffer()`: serializes tile width/height descriptors into DMA memory and sets tile-related registers.
  - `compute_header_skip_length()`: computes bit count to skip in slice headers after `slice_type`, based on SPS/PPS/decode flags.
  - `set_params()`: massive HEVC syntax-to-register translation routine.
  - `set_ref_pic_list()` / `set_ref()`: build hardware ref lists, POC diffs, DPB addresses, output addresses, and long-term bitmap.
  - `prepare_scaling_list_buffer()`: serializes scaling matrices column-major into hardware layout.
  - `hantro_g2_hevc_dec_run()`: preparation, reference setup, buffer/tile/scaling setup, then start.
- Dependencies:
  - Preparation/allocation helpers from `hantro_hevc.c`.
  - G2 register descriptors, common offset helpers, and HEVC ref-buffer tracking helpers.
- Integration role:
  - Hardware-facing half of HEVC support; `hantro_hevc.c` owns aux buffer allocation and policy validation.
- Risks:
  - `get_dpb_index()` returns the input index unless it is greater than `num_active_dpb_entries`; it does not translate POC values to DPB slots, so correctness depends on the decode-param arrays already being slot indices where expected.
  - Tile and scaling-list buffer formats are hardware-specific and opaque; small layout mistakes would fail silently as decode corruption.
  - Reference-buffer addition uses one internal bookkeeping table and can fail with `-EINVAL` if slots are exhausted.
- Study notes:
  - Compression address programming is always emitted; `g2_ref_compress_bypass` later decides whether hardware interprets those buffers.
