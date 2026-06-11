# Research: sources/bpf-next/net/atm/pppoatm.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/pppoatm.c`
- Purpose: RFC2364 PPP-over-ATM backend, binding an ATM VCC to the PPP generic channel layer with VC/LLC/autodetect encapsulation.
- Important symbols: `struct pppoatm_vcc` stores wrapped callbacks and PPP channel state; `pppoatm_push()`/`pppoatm_pop()` intercept ATM RX/TX completion; `pppoatm_send()` is the PPP transmit path; `pppoatm_assign_vcc()` installs the backend; `pppoatm_ioctl()` handles `ATM_SETBACKEND`, `PPPIOCGCHAN`, `PPPIOCGUNIT`.
- Dependencies: depends on common ATM VCC send/recv semantics, PPP channel registration APIs, and the generic ATM ioctl extension list.
- Integration role: dynamically attaches on `ATM_SETBACKEND` with backend `ATM_BACKEND_PPP`; reuses existing VCC callbacks and restores them on detach.
- Risks: concurrency is subtle around `inflight`, `BLOCKED`, socket ownership, and tasklet wakeups; autodetect mode mutates encapsulation and MTU after first matching RX frame; lifetime management depends on preserving/restoring old callback pointers and module refs correctly.
- Study notes: key flow is `ATM_SETBACKEND` -> `pppoatm_assign_vcc()` -> PPP channel registration; TX backpressure is packet-count based and intentionally separate from raw `atm_may_send()` limits.
