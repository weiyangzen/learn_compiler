# Research: sources/bpf-next/include/uapi/linux/atmlec.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atmlec.h`
- Purpose: ATM LANE daemon/kernel interface and data/control socket declarations.
- Important symbols/configuration: `ATMLEC_CTRL`, `DATA`, `MCAST`; `atmlec_msg_type`; `struct atmlec_config_msg`, `struct atmlec_msg`, `struct atmlec_ioc`; `MAX_LEC_ITF`.
- Dependencies/integration: uses ATM addresses/QoS plus Ethernet MAC sizing, representing the userspace daemon protocol for LAN Emulation.
- Risks: union-heavy message struct with mode-dependent fields and optional LANE2 TLVs; semantic correctness depends on matching `type`.
- Study notes: `atmlec_msg` is the core schema; read comments on proxying and LANE2-specific fields carefully.
