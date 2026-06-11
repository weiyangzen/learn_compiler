# Research: sources/bpf-next/drivers/media/pci/cx23885/cx23885-ioctl.h

Source group: `group-002160-3a62a137c7c1`
Grouped report: `Docs/researches/groups/group-002160-3a62a137c7c1_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-ioctl.h`
- Purpose: declarations for shared ioctl helpers.
- Important symbols/configuration: always exports `cx23885_g_chip_info`; register get/set are only declared under `CONFIG_VIDEO_ADV_DEBUG`.
- Dependencies: callers must already include relevant V4L2/file types.
- Integration role: lets `cx23885-video.c` wire optional debug ioctls into its ioctl table.
- Risks: none beyond conditional API shape under config.
- Study notes: public surface intentionally mirrors what `video_ioctl_ops` conditionally exposes.
