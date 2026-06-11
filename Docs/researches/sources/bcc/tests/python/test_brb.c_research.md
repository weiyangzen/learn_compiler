# Research: sources/bcc/tests/python/test_brb.c

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/test_brb.c`
- Purpose: eBPF data-plane program implementing a custom bridge/router topology with tail calls and several coordination maps.
- Important symbols/config: `BPF_PROG_ARRAY(jump)`, multiple `BPF_ARRAY`/`BPF_HASH` maps for PEM and two bridges; entry programs `pem`, `br1`, `br2`; packet metadata is passed through `skb->cb`/`tc_index`.
- Dependencies: `bcc/proto.h` parsing helpers and tc `__sk_buff` context.
- Integration role: paired with `test_brb.py` to validate multi-program packet forwarding, MAC learning, router redirection, and stats accounting.
- Risks/study notes: uses implicit packet parsing assumptions and mutable `skb` metadata; correctness depends on tc ingress placement and stable custom conventions in `cb[]`.
