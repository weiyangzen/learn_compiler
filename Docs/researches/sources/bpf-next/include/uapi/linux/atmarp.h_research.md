# Research: sources/bpf-next/include/uapi/linux/atmarp.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atmarp.h`
- Purpose: ATM ARP kernel-daemon control interface definitions.
- Important symbols/configuration: retry/unresolved-packet limits; ioctls `ATMARPD_CTRL`, `ATMARP_MKIP`, `SETENTRY`, `ENCAP`; control message enum `atmarp_ctrl_type`; `struct atmarp_ctrl`.
- Dependencies/integration: used between kernel ATM CLIP layer and an ATM ARP daemon.
- Risks: daemon-facing protocol with small message set; wrong control-flow handling would break address resolution rather than fail locally.
- Study notes: understand it as a control socket protocol, not a general socket API.
