# Research: sources/bpf-next/drivers/staging/media/tegra-video/video.h

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/tegra-video/video.h`
Purpose: small shared header for the top-level Tegra video aggregate object and exported driver symbols.

- Important symbols: `struct tegra_video_device` bundles `v4l2_device`, `media_device`, and pointers to discovered VI/CSI blocks; exports TPG node setup/cleanup and platform-driver declarations for VI/VIP/CSI.
- Dependencies: host1x/media/V4L2 plus `vi.h` for channel cleanup prototypes and VI type definitions.
- Integration role: connects top-level `video.c` with subdrivers without exposing more internal detail than necessary.
- Risks: only VI and CSI pointers are stored, so any future shared state beyond those blocks would need header growth.
- Study notes: VIP is not stored here because it behaves as a normal bridge subdevice inside graph discovery rather than as a special globally referenced block.
