# Research: sources/bpf-next/include/linux/mfd/rz-mtu3.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/rz-mtu3.h`
Defines Renesas RZ MTU3 timer register offsets, per-channel/shared register access API, channel ownership helpers, and core/channel data structures. Important pieces are the special-case MTU5 register layout, shared-reg offsets, inline `rz_mtu3_request_channel()` arbitration, and typed read/write helpers for 8/16/32-bit channel/shared access. Integration risk is concurrency and channel topology: users must request/release channels correctly and respect that MTU5 differs materially from other channels.
