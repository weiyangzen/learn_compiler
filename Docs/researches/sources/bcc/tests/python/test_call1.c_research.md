# Research: sources/bcc/tests/python/test_call1.c

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/test_call1.c`
- Purpose: small tail-call parser demo for tc packets.
- Important symbols/config: `BPF_PROG_ARRAY(jump, 64)`, `BPF_ARRAY(stats, u64, 64)`, enum states, entry programs `parse_ether`, `parse_arp`, `parse_ip`, `eop`; uses `bpf_dext_pkt` and `jump.call`.
- Dependencies: tc `__sk_buff`.
- Integration role: paired with Python setup that loads each stage and populates the program array.
- Risks/study notes: no `break` after switch cases in `parse_ether`; intended tail-call fallthrough behavior depends on `jump.call` not returning when successful.
