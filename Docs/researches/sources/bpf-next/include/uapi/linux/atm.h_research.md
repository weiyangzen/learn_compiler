# Research: sources/bpf-next/include/uapi/linux/atm.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atm.h`
- Purpose: top-level ATM userspace ABI: protocol constants, QoS/traffic descriptors, PVC/SVC sockaddr layouts, socket options, and header/PTI bit definitions.
- Important symbols/configuration: AAL constants, cell sizes, `SO_ATM*` option encoding macros, ATM cell header masks, traffic classes, `struct atm_trafprm`, `struct atm_qos`, `struct sockaddr_atmpvc`, `struct sockaddr_atmsvc`, and small inline “address in use” helpers.
- Dependencies/integration: central header that pulls in `atmapi.h`, `atmsap.h`, `atmioc.h`; many other ATM headers layer on it.
- Risks: many magic numeric protocol values; `__SO_ENCODE` packs level/number/size into a single integer and assumes a narrow level field; static inline helpers take structs by value.
- Study notes: this is the semantic root of the ATM stack. Learn PVC vs SVC address forms and QoS structs first.
