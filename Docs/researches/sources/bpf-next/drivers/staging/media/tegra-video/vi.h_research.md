# Research: sources/bpf-next/drivers/staging/media/tegra-video/vi.h

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/tegra-video/vi.h`
Purpose: declarations for Tegra VI core data structures, format descriptors, and backend operations.

- Important symbols: defaults (`TEGRA_DEF_WIDTH/HEIGHT`), custom control ID `V4L2_CID_TEGRA_SYNCPT_TIMEOUT_RETRY`, `struct tegra_vi_ops`, `struct tegra_vi_soc`, `struct tegra_vi_channel`, `struct tegra_channel_buffer`, `enum tegra_image_dt`, and `struct tegra_video_format`.
- Dependencies: host1x, media/V4L2/vb2 APIs, and CSI types via `csi.h`.
- Integration role: defines the contract between common VI code and SoC-specific implementations, and encodes the per-channel capture state layout used across `vi.c`, `tegra20.c`, and `tegra210.c`.
- Risks: `MAX_FORMAT_NUM` is a fixed bitmap size, so supported-format tables must stay below that ceiling; several comments assume multi-threaded capture semantics that differ by SoC backend.
- Study notes: `tegra_video_format` combines CSI data-type info, mbus code, memory format, and V4L2 fourcc, making it the key cross-layer format mapping structure.
