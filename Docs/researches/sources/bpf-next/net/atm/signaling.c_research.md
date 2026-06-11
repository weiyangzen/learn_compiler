# Research: sources/bpf-next/net/atm/signaling.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/signaling.c`
- Purpose: kernel side of ATM SVC signaling-daemon integration (`atmsigd`), including message queueing, control VCC attach, and response processing.
- Important symbols: global `sigd`; `find_get_vcc()` validates user-passed opaque VCC pointers against `vcc_hash`; `sigd_send()` processes daemon replies (`as_okay`, `as_error`, `as_indicate`, `as_close`, `as_modify`, party ops); `sigd_enq2()` builds outbound signaling messages; `sigd_attach()` binds a meta VCC to the fake signaling device.
- Dependencies: depends on VCC hash/lock from common code, SVC socket semantics, and `struct atmsvc_msg` ABI from ATM headers.
- Integration role: mediates between kernel SVC sockets and the userspace signaling daemon through a special ATM VCC.
- Risks: pointer-based protocol ABI is unusual and dangerous; correctness depends on `find_get_vcc()` validation and reference pairing; `sigd` is a global singleton; close/error handling touches multiple flags and wakeups.
- Study notes: trace the bidirectional message flow: kernel queues via `sigd_enq*()`, daemon replies arrive through `sigd_send()`. `as_indicate` is the accept/listen path handoff.
