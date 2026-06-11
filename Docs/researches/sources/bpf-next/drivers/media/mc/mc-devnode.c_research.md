# Research: sources/bpf-next/drivers/media/mc/mc-devnode.c

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/mc/mc-devnode.c`
Character-device infrastructure for `/dev/media*`, handling minor allocation, open/unregister races, forwarding file ops to media-device-specific handlers, and bus registration. Important symbols are `media_devnode_register`, `media_devnode_unregister_prepare`, `media_devnode_unregister`, `media_open`, and the global bitmap/lock for 256 media minors. It integrates beneath `mc-device.c` by exposing media devices as char devices with reference-counted lifetimes; risks are concurrency around unregister/open, dependence on correct `MEDIA_FLAG_REGISTERED` transitions, and subtle `put_device` ownership rules. Study notes: this is generic device-node plumbing, not graph logic.
