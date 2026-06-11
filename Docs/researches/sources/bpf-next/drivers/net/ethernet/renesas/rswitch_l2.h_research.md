# Research: sources/bpf-next/drivers/net/ethernet/renesas/rswitch_l2.h

Source group: `group-002632-43f18eb6d292`
Grouped report: `Docs/researches/groups/group-002632-43f18eb6d292_research.md`

## `sources/bpf-next/drivers/net/ethernet/renesas/rswitch_l2.h`
- Purpose: small public interface for rswitch L2 offload support.
- Important symbols: `rswitch_update_l2_offload()`, `rswitch_register_notifiers()`, `rswitch_unregister_notifiers()`.
- Dependencies/configuration: depends on `struct rswitch_private` from `rswitch.h`.
- Integration role: lets the main switch driver trigger L2 recomputation and own notifier lifecycle without duplicating switchdev plumbing.
- Risks/study notes: the header is intentionally thin; behavior is entirely in `rswitch_l2.c`, so this file mainly marks subsystem boundaries.
