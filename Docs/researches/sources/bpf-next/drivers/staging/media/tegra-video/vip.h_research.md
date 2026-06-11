# Research: sources/bpf-next/drivers/staging/media/tegra-video/vip.h

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/tegra-video/vip.h`
Purpose: declarations for the VIP bridge abstraction.

- Important symbols: pad indices `TEGRA_VIP_PAD_SINK`/`SOURCE`; `struct tegra_vip_channel`; `struct tegra_vip_ops` with only `vip_start_streaming`; `struct tegra_vip_soc`; `struct tegra_vip`.
- Dependencies: media/V4L2 async/subdev APIs.
- Integration role: defines the minimal contract needed by `vip.c` and the Tegra20-specific backend in `tegra20.c`.
- Risks: the interface is intentionally narrow, so any future VIP stop/recovery/config needs would require expanding the ops struct.
- Study notes: VIP is modeled strictly as a V4L2 bridge entity, with most actual capture work still handled by the VI backend.
