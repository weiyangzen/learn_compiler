# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_g2_vp9_dec.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_g2_vp9_dec.c`
G2 VP9 stateless decoder backend with full frame-context, segmentation, tile, and probability-table management.

- Purpose:
  - Performs VP9 spec-side state transitions not handled by userspace, serializes hardware probability/context memory, programs references/tiles/segment maps/source layout, and updates frame contexts after completion.
- Important symbols:
  - `start_prepare_run()`: fetches controls, runs `hantro_start_prepare_run()`, selects/reset frame context, updates probabilities from compressed header.
  - `config_*()` family:
    - `config_output()`, `config_ref_registers()`, `config_tiles()`, `config_segment()`, `config_loop_filter()`, `config_picture_dimensions()`, `config_bit_depth()`, `config_quant()`, `config_others()`, `config_compound_reference()`, `config_probs()`, `config_counts()`, `config_seg_map()`, `config_source()`.
  - `hantro_g2_vp9_dec_done()`: post-decode probability adaptation and frame-context persistence.
- Dependencies:
  - V4L2 VP9 helper library (`v4l2_vp9_*` functions/constants).
  - G2 common offset helpers and `struct hantro_vp9_dec_hw_ctx` defined in `hantro_hw.h`.
- Integration role:
  - Most stateful/statistical codec backend in this subset; it bridges stateless userspace controls to internally stateful VP9 hardware context memory.
- Risks:
  - Probability/context buffer serialization is dense and format-specific; tail padding fields are manually zeroed in many places.
  - Source-header handling differs for `legacy_regs` vs non-legacy G2 variants; stream base and start-bit computation must match hardware generation.
  - `hantro_g2_vp9_dec_run()` calls `hantro_end_prepare_run()` even when `start_prepare_run()` failed, which is deliberate cleanup but worth tracing with request-control lifetimes.
- Study notes:
  - `get_ref_buf()` and related paths treat missing/invalid refs as “self-reference” to the current destination buffer, mirroring other codecs’ resilience strategy.
  - `hantro_g2_vp9_dec_done()` is where adaptive probability evolution happens; decode correctness spans both run and done callbacks.
