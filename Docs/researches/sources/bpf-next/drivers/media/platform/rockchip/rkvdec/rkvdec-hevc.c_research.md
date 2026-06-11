# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-hevc.c

Source group: `group-002208-b22c646bab5d`
Grouped report: `Docs/researches/groups/group-002208-b22c646bab5d_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-hevc.c`
- Purpose: HEVC backend that allocates the private DMA table, serializes SPS/PPS and software-built RPS packets, programs references/strides/registers, and launches hardware decode.
- Important symbols/configuration: `RKV_SCALING_LIST_SIZE`, `RKV_PPS_SIZE`, `RKV_PPS_LEN`, `RKV_RPS_SIZE`, `RKV_RPS_LEN` size hardware packet regions; `struct rkvdec_hevc_priv_tbl` contains CABAC/scaling/PPS/RPS blobs; `assemble_hw_pps()` writes the serialized PPS/SPS packet; `assemble_sw_rps()` packs slice reflists and RPS bit offsets into the 8-word-per-slice hardware format; `config_registers()` sets stream/output/ref/PPS/RPS addresses and stride fields; `rkvdec_hevc_validate_sps()` enforces supported chroma/depth/dimensions; `rkvdec_hevc_fmt_ops` exposes the backend interface.
- Dependencies: HEVC common helpers, CABAC data, register definitions, DMA/vb2/V4L2 stateless HEVC controls, and generic `rkvdec` core services.
- Integration role: codec-specific execution backend for HEVC within the Rockchip decoder framework; it mirrors the H.264 backend but with HEVC-specific packet layouts and quirks.
- Risks: `assemble_sw_rps()` only serializes up to 15 DPB refs into register bases and assumes slice reflist indexing matches decode params; the RPS/PPS bitfield packing is highly opaque and hard to verify without hardware docs; `rkvdec_hevc_validate_sps()` only allows chroma formats `0` and `1`, which is stricter than the H.264 path and may reject some control combinations intentionally.
- Study notes: unlike H.264, HEVC’s start path does not pre-validate SPS via control lookup before allocation in `start()`; validation happens in `try_ctrl()`. Also, HEVC decode start optionally disables QoS via a visible variant quirk and toggles `RKVDEC_WR_DDR_ALIGN_EN` based on tile usage.
