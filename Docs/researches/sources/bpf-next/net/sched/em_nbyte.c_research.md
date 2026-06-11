# Research: sources/bpf-next/net/sched/em_nbyte.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/em_nbyte.c`
Purpose: ematch for exact byte-pattern comparison over an arbitrary packet region.

Important symbols/configuration: `nbyte_data` stores `tcf_em_nbyte` header plus an inline pattern blob. `em_nbyte_change()` validates that the payload length covers the advertised pattern.

Dependencies: tc base-pointer and bounds helpers plus simple `memcmp()`.

Integration role: `em_nbyte_match()` resolves the requested packet layer, advances by offset, checks bounds, and compares `hdr.len` bytes against the stored pattern. Configuration is copied verbatim into ematch-private storage.

Risks: exact-match only, no masks or transforms; userspace must provide a coherent length/pattern pair; performance scales linearly with pattern length.

Study notes: this is the byte-string counterpart to `em_cmp.c`: custom `change()` for variable-length private data, simple runtime match logic.
