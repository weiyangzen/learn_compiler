# Research: sources/bpf-next/net/atm/svc.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/svc.c`
- Purpose: ATM SVC socket family (`PF_ATMSVC`) built around userspace signaling coordination and common VCC transport.
- Important symbols: `svc_bind()`, `svc_connect()`, `svc_listen()`, `svc_accept()`, `svc_release()`, `svc_change_qos()`; `svc_proto_ops` wires SVC-specific socket operations; `svc_ioctl()` adds addparty/dropparty support.
- Dependencies: heavily depends on `signaling.c` (`sigd_enq*`, `sigd` state), `common.c` VCC transport helpers, and address/QoS flags in `atm_vcc`.
- Integration role: implements full connection-oriented ATM SVC semantics on top of the signaling daemon plus underlying VCC allocation.
- Risks: many sleep/wait loops depend on `ATM_VF_WAITING`, `ATM_VF_REGIS`, `ATM_VF_RELEASED`, `ATM_VF_CLOSE`, and daemon availability; abort path in `svc_connect()` is complex; accept queue uses SKBs carrying signaling messages.
- Study notes: main state machine is userspace-signal first, then `vcc_connect()` for data path. Compare with `pvc.c` to isolate what signaling adds.
