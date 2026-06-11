# Research: sources/bpf-next/net/atm/common.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/common.c`
- Purpose: core ATM VCC/socket implementation shared by PVC and SVC families: socket lifecycle, connect/send/recv/poll, QoS validation, device notification, module init/exit.
- Important symbols: global `vcc_hash[]` and `vcc_sklist_lock` track live VCC sockets; `vcc_proto` defines `struct proto`; `vcc_create()`, `vcc_connect()`, `vcc_sendmsg()`, `vcc_recvmsg()`, `vcc_poll()` are the common data path; `adjust_tp()`, `check_qos()`, `find_ci()` implement traffic/AAL and VPI/VCI assignment rules.
- Dependencies: relies on ATM device ops from `struct atmdev_ops` (`open`, `close`, `send`, `pre_send`, `change_qos`), protocol initializers from `protocols.h`, PVC/SVC registration helpers, `resources.*` device lookup/mutexes, and signaling helpers for SVC/meta VCC state.
- Integration role: central bridge between Linux socket layer and ATM drivers; PVC/SVC `proto_ops` mostly wrap into this file; module init wires up `proto_register`, PVC/SVC families, `/proc`, and sysfs.
- Risks: heavy lock/refcount sensitivity around `vcc_hash`; `find_ci()` uses static scan cache (`p`, `c`) shared across devices; send path mixes wait queues, socket state flags, and driver callbacks; error unwinding must balance module/device refs.
- Study notes: trace `vcc_create()` -> `vcc_connect()` -> `__vcc_connect()` -> AAL init -> driver `open`; teardown is `vcc_release()`/`vcc_destroy_socket()`. Poll/send readiness depends on `ATM_VF_*` flags plus `sk_wmem_alloc`.
