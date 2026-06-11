# Research: sources/bpf-next/include/uapi/linux/atmsvc.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atmsvc.h`
- Purpose: ATM signaling daemon interface definitions.
- Important symbols/configuration: control ioctl `ATMSIGD_CTRL`; `enum atmsvc_msg_type`; `struct atmsvc_msg`; policy macro `SELECT_TOP_PCR`.
- Dependencies/integration: combines ATM kernel pointer tokens, PVC/SVC addresses, QoS, and SAP into a daemon-facing control message.
- Risks: signaling state machine is encoded in message types/comments rather than types alone; `reply` carries overloaded success/error semantics.
- Study notes: focus on the message envelope and the comments about PCR selection and reply meanings.
