# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-h264.c

Source group: `group-002208-b22c646bab5d`
Grouped report: `Docs/researches/groups/group-002208-b22c646bab5d_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-h264.c`
- Purpose: H.264 backend that allocates private DMA tables, serializes SPS/PPS/scaling/RPS state into hardware format, programs registers, and starts decode.
- Important symbols/configuration: `RKV_CABAC_INIT_BUFFER_SIZE` and `RKV_ERROR_INFO_SIZE` size private-table regions; `struct rkvdec_h264_priv_tbl` is the hardware blob; `set_ps_field()` writes arbitrary bitfields into serialized PPS packets; `assemble_hw_pps()` translates V4L2 SPS/PPS/DPB state to the hardware packet; `config_registers()` sets stream/base/stride/ref/PPS/RPS/error buffers; `rkvdec_h264_start()/stop()/run()` implement backend lifecycle; `rkvdec_h264_fmt_ops` exposes the backend ops table.
- Dependencies: common H.264 helpers, CABAC tables, register definitions, V4L2 stateless H.264 controls, DMA-coherent allocation, and the generic `rkvdec` core hooks (`rkvdec_run_preamble/postamble`, watchdog, MMIO helpers).
- Integration role: this is the codec-specific execution engine behind the generic Rockchip decoder framework for H.264 streams.
- Risks: packet serialization is dense and hardware-specific, so offset mistakes are hard to detect; `assemble_hw_pps()` depends on userspace-provided `column_width_minus1`/`row_height_minus1`-style arrays already normalized elsewhere; reference fallback to the destination buffer hides missing refs but could make corruption look like decode success.
- Study notes: the backend copies `rkvdec_h264_cabac_table` into DMA memory at start, then points `cabactbl_base` at that copy; SPS width/height are written in macroblock units, deliberately allowing decode into a larger allocation.
