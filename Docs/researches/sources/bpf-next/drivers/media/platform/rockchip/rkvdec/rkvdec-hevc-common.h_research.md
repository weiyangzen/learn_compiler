# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-hevc-common.h

Source group: `group-002208-b22c646bab5d`
Grouped report: `Docs/researches/groups/group-002208-b22c646bab5d_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-hevc-common.h`
- Purpose: declares HEVC runtime state, scaling and RPS hardware layouts, and the shared helper API.
- Important symbols: `struct rkvdec_rps_refs`, `struct rkvdec_rps_short_term_ref_set`, `struct rkvdec_rps`, `struct rkvdec_hevc_run`, and `struct scaling_factor`.
- Dependencies: mem2mem, Linux integer types, and [`rkvdec.h`].
- Integration role: defines the memory-format contract used by HEVC helpers and the backend’s private DMA table.
- Risks: heavy use of packed bitfields again makes layout compiler- and hardware-sensitive; `struct rkvdec_rps_short_term_ref_set` is especially dense and easy to mismatch with hardware expectations.
- Study notes: `struct scaling_factor` documents the hardware’s nontrivial layout: `scalingfactor0`, rotated/copied `scalingfactor1`, compact DC coefficients, then padding.
