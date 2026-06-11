# Research: sources/bpf-next/include/uapi/linux/rkisp1-config.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/rkisp1-config.h`
- Purpose: large UAPI contract for Rockchip ISP1 image pipeline configuration, statistics, and newer extensible block-based parameter buffers. It defines both legacy monolithic `rkisp1_params_cfg`/`rkisp1_stat_buffer` and extensible `rkisp1_ext_params_*` ABI.
- Important symbols/config: module bitmasks `RKISP1_CIF_ISP_MODULE_*`, stats bitmasks `RKISP1_CIF_ISP_STAT_*`, hardware-version enum `rkisp1_cif_isp_version`, many per-block size/limit macros, and `RKISP1_EXT_PARAMS_MAX_SIZE` for the variable block buffer upper bound.
- Dependencies/integration: depends on `linux/types.h` and `linux/media/v4l2-isp.h`; user space must align with media device `hw_revision` to interpret version-dependent array lengths for AE, histogram, and gamma tables.
- ABI details: many structs embed fixed-size arrays sized to the maximum supported hardware revision, with comments explaining how much is valid on v10 vs v12+. Extensible blocks are `aligned(8)` and reuse generic `v4l2_isp_params_block_header`.
- Risks: version-sensitive arrays are easy to mis-size; bitfield-style packing is encoded manually through macros rather than C bitfields, so callers must shift/mask correctly. `RKISP1_EXT_PARAMS_MAX_SIZE` is a sum of struct sizes and must track new block additions exactly.
- Study notes: treat this header as a hardware-facing ABI map; the key mental model is “measurement config + processing config + stats output + extensible per-block replacement path”.
