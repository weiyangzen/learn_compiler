# Research: sources/bpf-next/net/atm/raw.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/raw.c`
- Purpose: raw AAL transport implementations for AAL0/AAL3/4/AAL5.
- Important symbols: `atm_push_raw()` queues inbound SKBs to socket receive queue; `atm_pop_raw()` completes TX accounting and wakes writers; `atm_send_aal0()` enforces ATM header/VPI/VCI privilege checks; `atm_init_aal*()` install callbacks into `atm_vcc`.
- Dependencies: used from `common.c` via `protocols.h`; delegates actual TX to driver `send`/`send_bh`.
- Integration role: default transport backend for non-specialized ATM VCCs.
- Risks: AAL0 send path trusts first 32 bits of payload as ATM header and only privileged users may override bound VPI/VCI; push/pop correctness is critical for memory accounting and socket wakeups.
- Study notes: AAL3/4 and AAL5 are nearly identical here; distinction is mostly which driver stats bucket/common QoS limits `common.c` chooses.
