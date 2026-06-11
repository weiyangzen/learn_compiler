# Research: sources/bpf-next/include/media/dvb_net.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/dvb_net.h`
Purpose: optional DVB network-interface helper exposing MPEG transport streams as `net_device`s. Important symbols: `struct dvb_net`, `DVB_NET_DEVICES_MAX`, `dvb_net_init`, `dvb_net_release`, plus disabled-config stubs. Dependencies: ties DVB device registration to `dmx_demux` and Linux networking when `CONFIG_DVB_NET` is enabled. Risks/study notes: the enabled/disabled dual API means callers can usually ignore config checks, but synchronization around `ioctl_mutex` and `remove_mutex` is central in the real implementation.
