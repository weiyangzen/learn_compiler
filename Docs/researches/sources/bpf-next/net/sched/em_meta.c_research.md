# Research: sources/bpf-next/net/sched/em_meta.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/em_meta.c`
Purpose: generic metadata ematch framework comparing two typed metadata operands, where either side can be a live kernel-derived value or a literal.

Important symbols/configuration: `meta_value` combines `tcf_meta_val` descriptor with stored literal/mask data; `meta_obj` is the runtime collected value/length pair; `meta_match` holds left/right operands. `__meta_ops` maps `(type,id)` to collectors, while `__meta_type_ops` defines per-type compare/change/dump/extra-transform behavior for `INT` and `VAR`.

Dependencies: broad kernel metadata access: skb fields, route info, VLAN tags, socket fields, device lookup, loadavg/random, plus tc/ematch APIs. Some collectors depend on packet locality or optional routing config.

Integration role: `em_meta_change()` parses `tcf_meta_hdr`, validates type/id compatibility, instantiates `meta_match`, and loads literal payloads when present. `em_meta_match()` calls `meta_get()` on both sides, applies any shift/mask extras, then compares according to the left operand’s configured operator. `dump()` reconstructs the header and stored literal data.

Risks: collector availability is uneven and many paths fail if the packet lacks a socket, route, or device context; integer and variable types have different extra-transform semantics; support is table-driven, so unsupported IDs return `-EOPNOTSUPP` at configuration time.

Study notes: read the header comment closely; it explains the model better than the code alone. For implementation, focus on `meta_get()`, `__meta_ops`, and `__meta_type_ops`.
