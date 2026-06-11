# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_intf.c

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_intf.c`
Implements timing-engine and tearcheck programming for output interfaces: video timing registers, programmable fetch, pingpong muxing, status/frame/line readback, MISR, TE/autorefresh control, vsync-source selection, and command-mode config2 programming. Integration is broad with video/cmd encoders and catalog-driven generation checks; main risks are complex timing math, DP-vs-DSI special cases, compressed/widebus data-window calculations, and polling-based autorefresh disable sequencing.
