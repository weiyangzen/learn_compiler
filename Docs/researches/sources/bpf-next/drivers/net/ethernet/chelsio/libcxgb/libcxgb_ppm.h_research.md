# Research: sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/libcxgb_ppm.h

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/libcxgb_ppm.h`
- Purpose: public definitions for Chelsio PagePod/DDP tag management.
- Important symbols: `struct cxgbi_pagepod_hdr`, `struct cxgbi_pagepod`, `struct cxgbi_tag_format`, `struct cxgbi_ppm`, and helpers for DDP-tag classification/encoding/decoding (`cxgbi_ppm_is_ddp_tag`, `cxgbi_ppm_make_non_ddp_tag`, `cxgbi_ppm_ddp_tag_get_idx`, `cxgbi_ppm_ddp_tag_update_sw_bits`).
- Dependencies: Linux bitmap/net/scatterlist/vmalloc infrastructure.
- Integration role: defines the ABI used by `libcxgb_ppm.c` and its callers to reason about hardware pagepods, free bits, color bits, and per-transfer metadata.
- Risks: the bit layout is tightly packed into 32-bit tags with reserved top bits for page selection; any mismatch between `tagmask` programming and `tformat` interpretation breaks tag decode/encode symmetry.
- Study notes: `cxgbi_tagmask_check()` is the best entry point for understanding how the tag’s free/index/color/reserved fields are derived.
