# Research: sources/bpf-next/net/atm/addr.h

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/atm/addr.h`
Purpose: header exposing the ATM address registry API.

Important symbols/configuration:
- Declares `atm_reset_addr`, `atm_add_addr`, `atm_del_addr`, `atm_get_addr`.

Dependencies/integration:
- Included by ATM core components needing local-address management.

Risks:
- None; thin API surface.

Study notes:
- Useful only as the public contract for `addr.c`.
