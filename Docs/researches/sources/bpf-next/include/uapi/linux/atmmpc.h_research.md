# Research: sources/bpf-next/include/uapi/linux/atmmpc.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atmmpc.h`
- Purpose: MPOA daemon/kernel interface for ATM shortcut routing/control.
- Important symbols/configuration: control/data ioctls, ingress/egress socket types, control-info structs (`in_ctrl_info`, `eg_ctrl_info`), MPC parameters, `struct k_message`, LLC/SNAP header, TLV/device-type constants, many daemon message type IDs.
- Dependencies/integration: builds atop ATM addresses/QoS and `atmapi.h`.
- Risks: protocol is stateful and daemon-coordinated; message IDs are opaque integers, and mixed endian/network fields require care.
- Study notes: treat `k_message` as the main wire payload and the message-type macros as the state machine vocabulary.
