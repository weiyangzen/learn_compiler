# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/tagger/interface/ia_css_tagger_common.h

Source group: `group-003329-2f9517cfbf37`
Grouped report: `Docs/researches/groups/group-003329-2f9517cfbf37_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/tagger/interface/ia_css_tagger_common.h`

Purpose: shared definition of the tagger circular-buffer element used by the SP/host tagging path.

- Important symbols/configuration:
  - `MAX_CB_ELEMS_FOR_TAGGER 14`, documented as one less than `NUM_CONTINUOUS_FRAMES` elsewhere.
  - `ia_css_tagger_buf_sp_elem_t` contains `frame`, `param`, `mark`, `lock`, and debug-only `exp_id`.

- Dependencies:
  - `system_local.h` and `type_support.h` for platform-local and fixed-width types.

- Integration role:
  - Defines the data unit stored in the tagger’s circular buffer; likely shared across firmware/host boundaries due to the compact fixed-width layout.

- Risks:
  - The size relationship to `NUM_CONTINUOUS_FRAMES` is comment-only in this file; drift is possible if that external constant changes.
  - The struct has no explicit packing/size assertion despite likely cross-boundary use.

- Study notes:
  - `mark` and `lock` suggest per-slot state management; `exp_id` is explicitly non-functional debug metadata.
