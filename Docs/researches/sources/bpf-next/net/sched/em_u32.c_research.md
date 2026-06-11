# Research: sources/bpf-next/net/sched/em_u32.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/em_u32.c`
Purpose: ematch that reuses a single `tc_u32_key` compare against skb data, effectively a lightweight one-key subset of the full `cls_u32` matcher.

Important symbols/configuration: payload is exactly `struct tc_u32_key`; registration uses fixed `datalen`. Matching uses `off`, `offmask`, `mask`, and `val`.

Dependencies: skb network-header pointer, optional `tcf_pkt_info` next-header state, and `tcf_valid_offset()`.

Integration role: `em_u32_match()` starts from the network header or `info->ptr`, applies masked next-header adjustment, advances by `key->off`, bounds-checks, then performs the standard `((data ^ val) & mask) == 0` test.

Risks: it reads a raw `__be32 *` from packet memory after only offset validation, so semantics assume alignment/access is acceptable on supported architectures; matching context changes if a prior ematch/classifier supplies `tcf_pkt_info`.

Study notes: useful as a compact reference for how `tc_u32_key` semantics are consumed outside the full `cls_u32` hash-table machinery.
