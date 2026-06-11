# Research: sources/bpf-next/drivers/net/eql.c

Source group: `group-002378-1f63b9bfd4bc`
Grouped report: `Docs/researches/groups/group-002378-1f63b9bfd4bc_research.md`

## `sources/bpf-next/drivers/net/eql.c`
- Purpose: legacy “Equalizer” master netdevice that load-balances outgoing traffic across enslaved serial-style slave interfaces using simple queue/load heuristics and private ioctls.
- Important symbols/config: `equalizer_t`/`slave_queue_t`/`slave_t` types come from `<linux/if_eql.h>`; `eql_timer()` periodically decays `bytes_queued` and removes downed slaves; `__eql_schedule_slaves()` picks the least-loaded active slave; `eql_slave_xmit()` rewrites `skb->dev` and transmits through the chosen slave.
- Control interface: `ndo_siocdevprivate` dispatches `EQL_ENSLAVE`, `EQL_EMANCIPATE`, and get/set master/slave config ioctls; setters require `CAP_NET_ADMIN` and compat syscalls are rejected with `-EOPNOTSUPP`.
- Dependencies: netdevice core, timers, linked lists, usercopy, and `if_eql.h` userspace ABI structures.
- Integration role: creates a single `eql` master device in module init; slave membership and weights are managed dynamically via private ioctls rather than modern rtnetlink APIs.
- Risks/study notes: this is old-style networking code with direct `dev->stats` updates and custom ioctls; it is functionally narrow and likely maintenance-sensitive. Scheduling math uses `bytes_queued * 8` and `priority_Bps`, so tuning behavior is crude. Master must already be up before enslaving.
