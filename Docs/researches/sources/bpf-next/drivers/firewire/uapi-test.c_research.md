# Research: sources/bpf-next/drivers/firewire/uapi-test.c

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firewire/uapi-test.c`
- Purpose: KUnit ABI guardrail for FireWire userspace-visible struct layouts from `linux/firewire-cdev.h`.
- Important symbols/config: validates `sizeof` and `offsetof` for `fw_cdev_event_response`, `fw_cdev_event_request3`, `fw_cdev_event_response2`, and `fw_cdev_event_phy_packet2`; explicitly handles `CONFIG_X86_32` alignment difference for `fw_cdev_event_response`.
- Dependencies/integration: directly protects UAPI compatibility for the FireWire character-device interface; failures indicate ABI drift that could break userspace.
- Risks: only covers a subset of exported structs and assumes fixed offsets are the compatibility contract; architecture-specific expectations are explicit only for one structure.
- Study notes: useful as a quick map of which FireWire UAPI additions are considered stable enough to pin (`request3`, `response2`, `phy_packet2` all noted as added in v6.5).
