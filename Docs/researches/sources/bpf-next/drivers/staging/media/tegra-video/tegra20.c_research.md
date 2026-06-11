# Research: sources/bpf-next/drivers/staging/media/tegra-video/tegra20.c

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/tegra-video/tegra20.c`
Purpose: Tegra20/Tegra30-specific implementation for VI, CSI, VIP, supported formats, and MIPI pad calibration.

- Important symbols: large register map for Tegra20 VI/CSI; `tegra20_vi_get_input_formats()` and `tegra20_vi_get_output_formats()` map mbus/fourcc to hardware enums; `tegra20_vi_enable()` flips an undocumented APB_MISC bit to make VI accessible; capture path is driven by `tegra20_channel_capture_frame()` plus a single kthread; SoC tables `tegra20_vi_soc`, `tegra20_csi_soc`, `tegra30_csi_soc`, `tegra20_vip_soc`.
- Dependencies: host1x syncpoints, runtime PM, MIPI calibration provider interface, VI/CSI/VIP common headers, Linux polling/delay/thread APIs.
- Integration role: supplies SoC callbacks plugged into the common VI/CSI/VIP layers for Tegra20 and Tegra30 systems.
- Risks: undocumented `tegra20_vi_enable()` register poke is fragile; capture always completes buffers with `VB2_BUF_STATE_DONE` in `tegra20_channel_capture_frame()` even on some timeout/error paths; RAW8/RAW10 are stored with `bpp = 2`, so storage is padded/expanded rather than tightly packed.
- Study notes: Tegra20 uses more direct single-shot programming and one capture thread, unlike Tegra210’s split start/finish thread model and more structured VI_CSI interface.
