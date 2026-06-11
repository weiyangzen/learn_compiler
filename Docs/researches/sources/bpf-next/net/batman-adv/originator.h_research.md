# Research: sources/bpf-next/net/batman-adv/originator.h

Source group: `group-004028-e0d4d96debae`
Grouped report: `Docs/researches/groups/group-004028-e0d4d96debae_research.md`

## `sources/bpf-next/net/batman-adv/originator.h`
- Purpose: declarations and inline refcount helpers for originator, neighbor, and related subobjects.
- Important symbols: creation/lookup APIs for originators, neighbor nodes, hardif neighbors, orig/neigh ifinfo, and originator VLAN objects; dump functions; purge hooks; hash lookup; and `batadv_choose_orig()` for MAC-to-bucket hashing via `jhash`.
- Lifetime helpers: inline `*_put()` wrappers centralize `kref_put()` for every major originator-related object type.
- Dependencies: relies on `main.h` structure declarations plus kernel `jhash`, `kref`, netlink, and skb types.
- Integration role: shared contract for routing, multicast forwarding, netlink dumps, and other subsystems that need originator/neighbor resolution.
- Risks/study notes: many ownership rules are implicit in names rather than comments; pair this header with the `.c` implementations when tracing refcount flow.
