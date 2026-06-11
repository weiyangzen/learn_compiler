# Research: sources/bpf-next/drivers/net/phy/sfp.h

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/sfp.h`
Purpose: private interface between the SFP socket implementation and SFP bus layer.
Important symbols/config: `struct sfp_quirk` separates capability overrides (`support`) from runtime fixups (`fixup`); `struct sfp_socket_ops` defines attach/start/stop and EEPROM/info callbacks; exported declarations cover PHY attach/detach, link up/down, module lifecycle, and socket registration.
Dependencies/integration: includes kernel `linux/sfp.h` types and is consumed by both `sfp.c` and `sfp-bus.c`.
Risks/study notes: minimal but central ABI inside this subsystem; understanding these ops clarifies how `sfp.c` and upstream consumers handshake.
