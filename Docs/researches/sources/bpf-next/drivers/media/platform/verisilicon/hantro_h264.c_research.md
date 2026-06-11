# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_h264.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_h264.c`
Generic H.264 stateless decode preparation and auxiliary-buffer management.

- Purpose:
  - Maintains DPB bookkeeping across runs, builds H.264 reflists, prepares CABAC/POC/scaling-list aux memory, and exposes helper queries for hardware backends.
- Important symbols:
  - `struct hantro_h264_dec_priv_tbl`: hardware-private DMA table containing CABAC init data, POCs, and scaling lists.
  - `prepare_table()`: fills POC table, valid/long-term bitmaps, current POC entries, scaling lists.
  - `update_dpb()`: matches new userspace DPB entries against cached internal slots by `reference_ts`.
  - `hantro_h264_get_ref_buf()`, `hantro_h264_get_ref_nbr()`: backend helpers for DPB slot addressing/numbering.
  - `deduplicate_reflist()`: special field-picture reflist collapsing to account for two fields sharing one buffer.
  - `hantro_h264_dec_prepare_run()`: fetches controls, updates DPB, builds reflists, computes `cur_poc`, prepares aux data.
  - `hantro_h264_dec_init()/exit()`: allocate/free coherent private table and seed CABAC init table.
- Dependencies:
  - V4L2 H.264 reflist builder helpers.
  - Shared capture-buffer DMA helpers from `hantro.h`.
- Integration role:
  - Non-hardware-specific H.264 logic consumed by `hantro_g1_h264_dec_run()` and other H.264 backends declared in `hantro_hw.h`.
- Risks:
  - DPB matching uses only `reference_ts`; if userspace reuses timestamps unexpectedly, cache-slot reuse may go wrong.
  - `hantro_h264_get_ref_buf()` returns current destination buffer on missing refs to keep hardware alive, which can mask upstream state errors.
  - `hantro_h264_mv_size()` is declared elsewhere, but its layout assumptions directly affect postprocessed/non-postprocessed buffer sizing here.
- Study notes:
  - The giant static `h264_cabac_table[]` is hardware ABI data, not algorithmic logic; audits should treat it as fixed firmware-like payload.
