# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_common.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_common.h`
Common conntrack primitives shared outside full conntrack internals.

- Important symbols: `struct ip_conntrack_stat`, `NFCT_INFOMASK`, `NFCT_PTRMASK`, `struct nf_conntrack { refcount_t use; }`, `nf_conntrack_destroy()`, `nf_conntrack_put()`, `nf_conntrack_get()`.
- Dependencies: `refcount.h` and uapi conntrack-common definitions.
- Integration role: exposes minimal lifetime management and stats structure without forcing all users to depend on the full conntrack implementation.
- Risks: `NFCT_*MASK` imply pointer tagging/bit packing conventions elsewhere; code using tagged conntrack pointers must mask carefully. Refcount helpers assume a valid object layout and final destroy implementation.
- Study notes: this is the “small surface” header for external users; richer conntrack state lives elsewhere.
