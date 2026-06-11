# Research: sources/bpf-next/include/linux/if_eql.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_eql.h`
- Purpose: internal data structures for the legacy EQL serial-link load balancer.
- Important symbols: `slave_t`, `slave_queue_t`, `equalizer_t`; fields track slave device membership, priorities, queued bytes, master device, and periodic timer.
- Dependencies/integration: depends on timers, spinlocks, list management, `net_device`, and `netdevice_tracker`.
- Risks: no helpers or invariants are encoded here, so lifetime/locking rules live elsewhere. `priority_bps` vs `priority_Bps` suggests historical unit duality that downstream code must interpret correctly.
- Study notes: this is a pure structure-definition header for an older subsystem; useful mostly to map field ownership.
