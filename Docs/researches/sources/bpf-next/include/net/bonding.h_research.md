# Research: sources/bpf-next/include/net/bonding.h

Source group: `group-003831-9555e3c924de`
Grouped report: `Docs/researches/groups/group-003831-9555e3c924de_research.md`

## `sources/bpf-next/include/net/bonding.h`
Purpose: main internal header for the bonding driver, defining core runtime objects (`bonding`, `slave`, parameters), helper macros, inline policy helpers, and subsystem integration entry points.

Important symbols/configuration: `struct bond_params`, `struct slave`, `struct bonding`, slave-list iteration helpers, activity/link-state helpers, ARP/IPv6 target helpers, mode predicates (`bond_is_lb`, `bond_mode_uses_xmit_hash`, etc.), and a large set of exported functions for creation, enslaving/releasing, transmit hashing, sysfs/debugfs/netlink/procfs integration, work scheduling, and active-slave management.

Dependencies: extensive kernel networking infrastructure: netdevice, timers, procfs, netpoll, inet/ipv6 helpers, workqueues, XFRM offload, BPF/XDP, RCU, and the mode-specific headers `bond_3ad.h`, `bond_alb.h`, `bond_options.h`.

Integration role: this is the bonding subsystem’s central structural contract. Mode-specific code, control-plane code, and data-plane code all depend on these types and inline helpers to maintain common semantics for link state, notification, and slave selection.

Risks: this header exposes many mutable fields and inline state transitions, so invariants are distributed rather than encapsulated. RCU, RTNL, workqueue, and spinlock rules are mixed in comments and helper usage; callers must honor the documented locking context. Boolean state is often packed into bitfields/flags, which can obscure ordering and notification semantics.

Study notes: begin with `struct bonding` and `struct slave`, then read the inline helpers as the canonical policy for state transitions. The mode predicates explain which parameters matter in which modes and are a good map for later implementation study.
