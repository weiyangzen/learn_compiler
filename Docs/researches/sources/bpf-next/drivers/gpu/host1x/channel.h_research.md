# Research: sources/bpf-next/drivers/gpu/host1x/channel.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/channel.h`
Defines `host1x_channel_list` and `host1x_channel`, embedding `host1x_cdma` and per-channel locking/register state. Dependencies are minimal plus `cdma.h`. This is the structural interface shared by submit, debug, and device-management code; study note: `submitlock` serializes user submits independently of the deeper `cdma.lock`.
