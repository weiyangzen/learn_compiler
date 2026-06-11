# Research: sources/bpf-next/drivers/staging/media/tegra-video/tegra210.c

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/tegra-video/tegra210.c`
Purpose: Tegra210-specific VI/CSI backend, including format table, capture engine programming, gang-port handling, and CSI test-pattern generation.

- Important symbols: Tegra210 VI/CSI register map; `tegra210_fmt_align()` enforces 64-byte surface alignment; `tegra_channel_capture_setup()` programs per-port VI_CSI image config; `tegra_channel_capture_frame()` manages syncpoint thresholds for each gang port; `tegra210_csi_port_start_streaming()` programs CIL/PP/TPG and D-PHY settle timing; `tegra210_tpg_frmrate_table` defines resolution/format-specific blanking/framerate values.
- Dependencies: host1x syncpoints, kthreads, V4L2/CSI common structs, Linux bitfield helpers, clocking.
- Integration role: plugs into common `vi.c` and `csi.c` through `tegra210_vi_soc` and `tegra210_csi_soc`, enabling Tegra210’s multi-channel CSI and optional internal TPG.
- Risks: YUV mbus-to-fourcc mappings in `tegra210_video_formats` are intentionally non-obvious and require careful verification; recovery logic increments syncpoints from CPU on timeout to unblock waits, which can mask repeated hardware faults.
- Study notes: wide-input “gang mode” is explicit: source frames wider than 1920 can be split across consecutive x4 ports, with side-by-side memory layout.
