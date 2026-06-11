# Research: sources/bpf-next/include/uapi/linux/can/netlink.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/can/netlink.h`
Defines CAN device configuration/status structures and rtnetlink attribute IDs. Core types are `can_bittiming`, `can_bittiming_const`, `can_clock`, `can_berr_counter`, `can_ctrlmode`, `can_device_stats`, plus enums for device state, top-level CAN attributes, TDC nested attributes, ctrlmode extension attributes, and PWM nested attributes. It depends only on `linux/types.h`; integration is with network link configuration tooling and drivers exposing CAN/CAN FD/CAN XL capabilities. Main risks are attribute-version skew and feature negotiation: many flags and nested attributes are optional or hardware-specific, so tools must not assume all kernels or controllers expose all fields.
