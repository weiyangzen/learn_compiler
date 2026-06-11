# Research: sources/bpf-next/net/netfilter/ipset/ip_set_list_set.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_list_set.c`
- Purpose: implements `list:set`, an ipset whose members are other named ipsets, preserving order and supporting optional before/after placement, timeout, counters/comments/skbinfo.
- Important symbols: `set_elem` holds RCU list links plus referenced `ip_set *`/ID; `set_adt_elem` carries target and relative reference IDs; core operations are `list_set_{k,u}{test,add,del}` and type variant `set_variant`.
- Dependencies: RCU list primitives, per-entry extension helpers from core ipset, set lookup/refcount helpers (`ip_set_get_byname`, `ip_set_put_byindex`, `ip_set_test/add/del`), and timer-based GC for timed-out members.
- Integration role: packet-path test/add/del walks member sets in order and delegates the operation to each child set; userspace path manages the ordered list of child set references and serializes via the nfnetlink mutex; create path installs a type-specific variant instead of using `ip_set_hash_gen.h`.
- Risks: loop prevention only rejects child sets whose type advertises `IPSET_TYPE_NAME`, so semantics rely on that feature bit; timed-out members remain until GC or explicit cleanup pass; ordering operations can fail with `REF_EXIST` when anchor elements are absent.
- Study notes: `list_set_uadd` can replace an expired slot in place; `cancel_gc` both stops the timer and flushes the list to release child-set references before destruction.
