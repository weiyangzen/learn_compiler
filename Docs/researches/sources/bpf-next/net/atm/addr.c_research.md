# Research: sources/bpf-next/net/atm/addr.c

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/atm/addr.c`
Purpose: local ATM address registry for per-device SVC/LECS addresses.

Important symbols/configuration:
- Validation helpers: `check_addr`, `identical`.
- Core operations:
  - `atm_reset_addr`
  - `atm_add_addr`
  - `atm_del_addr`
  - `atm_get_addr`
- `notify_sigd` signals the ATM signaling daemon about interface-address changes via `sigd_enq`.

Dependencies/integration:
- Operates on `struct atm_dev` lists `local` and `lecs`, protected by `dev->lock`.
- Uses signaling-layer interface from `signaling.h`.

Risks:
- `atm_get_addr` allocates under spinlock with `GFP_ATOMIC`; safe but costly for large address lists.
- `check_addr` enforces null-terminated public address strings and valid family, so malformed userspace data is rejected early.

Study notes:
- Local vs LECS addresses are handled through the same list logic with a head selector.
