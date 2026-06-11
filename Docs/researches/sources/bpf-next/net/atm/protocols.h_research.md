# Research: sources/bpf-next/net/atm/protocols.h

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/protocols.h`
- Purpose: declares AAL transport initializer entry points.
- Important symbols: `atm_init_aal0()`, `atm_init_aal34()`, `atm_init_aal5()`.
- Dependencies: callers need `struct atm_vcc`; implementations live in `raw.c`.
- Integration role: lets `common.c::__vcc_connect()` select transport behavior by `qos.aal`.
- Risks: none in the header itself; semantics are callback installation into `atm_vcc`.
- Study notes: small but important abstraction boundary between generic VCC connect logic and AAL-specific send/push/pop setup.
