# Research: sources/bpf-next/net/atm/pvc.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/pvc.c`
- Purpose: ATM PVC socket family glue (`PF_ATMPVC`) over the common VCC implementation.
- Important symbols: `pvc_bind()`/`pvc_connect()` route to `vcc_connect()`; `pvc_proto_ops` wires standard socket operations to common helpers; `pvc_create()` restricts support to `init_net`.
- Dependencies: `common.c` provides nearly all real behavior; `resources.h` and kernel socket helpers support registration.
- Integration role: minimal protocol-family wrapper that exposes ATM PVC sockets to userspace.
- Risks: relies on caller-visible partial-bind semantics via `ATM_VF_PARTIAL`; little local validation beyond address family/length.
- Study notes: good example of how thin PVC is compared with SVC: no signaling daemon, no accept/listen complexity, mostly just bind/connect/getname wrappers.
