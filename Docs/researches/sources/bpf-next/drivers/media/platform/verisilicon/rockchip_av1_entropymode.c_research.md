# Research: sources/bpf-next/drivers/media/platform/verisilicon/rockchip_av1_entropymode.c

Source group: `group-002225-43420148b38e`
Grouped report: `Docs/researches/groups/group-002225-43420148b38e_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_av1_entropymode.c`
- Purpose: AV1 default entropy/CDF data and helper routines for selecting, initializing, retrieving, and storing per-reference CDF state for Rockchip AV1 decode.
- Important symbols: many `default_*_cdf` tables, `rockchip_av1_get_q_ctx()`, `rockchip_av1_default_coeff_probs()`, `rockchip_av1_set_default_cdfs()`, `rockchip_av1_get_cdfs()`, `rockchip_av1_store_cdfs()`.
- Configuration/state: CDF defaults are split into large static tables, with coefficient-related tables selected by quantizer bucket (`base_qindex` -> 4 contexts). `rockchip_av1_get_cdfs()` points the decode context at a reference frame’s saved CDFs; `rockchip_av1_store_cdfs()` writes updated state back to refreshed reference slots.
- Dependencies: `hantro.h` for `struct hantro_ctx`, local schema/header definitions in `rockchip_av1_entropymode.h`, `memcpy`.
- Integration role: supplies the software-maintained AV1 probability state that hardware decode needs across frames and reference refreshes.
- Risks: extremely ABI/data-shape sensitive; most logic is bulk `memcpy`, so wrong destination dimensions would silently corrupt adjacent fields; `rockchip_av1_store_cdfs()` copies by value, which is correct but expensive and easy to misuse if structures change.
- Study notes: the essential logic is small; most of the file is immutable reference data. Read the helper functions after skimming the struct definitions in the header.
