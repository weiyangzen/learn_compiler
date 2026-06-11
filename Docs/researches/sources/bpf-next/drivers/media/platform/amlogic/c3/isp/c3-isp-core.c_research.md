# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-core.c

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-core.c`
- Purpose: V4L2 subdevice for the C3 ISP core. It owns the main sink/source pads, negotiates media-bus formats, programs core frame/phase registers, emits `V4L2_EVENT_FRAME_SYNC`, and coordinates upstream streaming.
- Important symbols/config: `c3_isp_core_fmts[]` is the authoritative pad/code table, including Bayer phase offsets and raw-vs-YUV classification. `c3_isp_core_cfg_format()` writes frame/input/stat-region sizes and applies phase offsets to BLC/WB/LNS, 3A, and demosaic blocks. `c3_isp_core_enable_streams()` only starts hardware when enabled output links match `isp->pipe.start_count`.
- Dependencies/integration: Relies on register helpers from `c3-isp-dev.c`, register macros from `c3-isp-regs.h`, and pad IDs/types from `c3-isp-common.h`. It sits between the MIPI-side producer and three resizer outputs plus params/stats metadata pads.
- Risks/study notes: `c3_isp_core_cfg_format()` dereferences `isp_fmt` without a null check, so correctness depends on prior format validation. `c3_isp_core_streams_ready()` compares `link->flags == MEDIA_LNK_FL_ENABLED`, which is stricter than testing the enabled bit and could miscount links if other flags are set. Output-source format/colorimetry follows sink width/height, but metadata pads are pass-through only.
