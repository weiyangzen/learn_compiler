# Research: sources/bpf-next/net/netfilter/ipset/ip_set_bitmap_ipmac.c

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_bitmap_ipmac.c`
- Purpose: implements `bitmap:ip,mac`, mapping IPv4 addresses in a fixed range to optional/required Ethernet MAC bindings.
- Important symbols/configuration:
  - `struct bitmap_ipmac_elem` stores `ether` and `filled` state (`MAC_UNSET`/`MAC_FILLED`).
  - Special timeout mode via `#define IP_SET_BITMAP_STORED_TIMEOUT`: incomplete entries can store a raw timeout before MAC is known.
  - ADT logic: `bitmap_ipmac_do_test()` returns `-EAGAIN` to request kernel-side completion when an IP exists without a MAC.
  - `bitmap_ipmac_kadt()` extracts MAC from Ethernet headers; `bitmap_ipmac_uadt()` accepts optional MAC from netlink.
- Dependencies/integration:
  - Uses the shared bitmap template and extension system.
  - Depends on valid L2 context (`ARPHRD_ETHER`, MAC header set) for kernel-side operations.
  - Registered as `bitmap:ip,mac` with `IPSET_DIM_TWO`.
- Risks/constraints:
  - Kernel tests/adds can fail with `-EINVAL` on non-Ethernet or insufficiently linearized L2 context.
  - Concurrency-sensitive MAC fill path clears the membership bit before overwriting MAC, using memory barriers.
  - Semantics are unusual: an entry may exist first as “IP present, MAC not yet resolved,” then be completed later.
- Study notes: this is the main example of `ipset` using `-EAGAIN` as a control-flow signal back into `ip_set_test()` for element completion.
