# Research: sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_tc.h

Source group: `group-002597-328aa1e361e3`
Grouped report: `Docs/researches/groups/group-002597-328aa1e361e3_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_tc.h`

- Purpose: declares the shared parser state and exported TC flower handler helpers.
- Important symbols: `struct vcap_tc_flower_parse_usage` holds the TC offload request (`fco`, `frule`), target VCAP rule/admin objects, protocol context (`l3_proto`, `l4_proto`, `tpid`), and `used_keys` bitmask.
- Dependencies: depends on external declarations for `struct flow_cls_offload`, `struct flow_rule`, `struct vcap_rule`, `struct vcap_admin`, and `enum vcap_key_field`; those must come from prior includes.
- Integration role: header boundary between generic VCAP TC orchestration and the per-dissector parse helpers implemented in `vcap_tc.c`.
- Risks: header guard is `__VCAP_TC__`, which is functional but uses reserved identifier style; include-order sensitivity is high because required types are not included here.
- Study notes: `used_keys` is central for later capability/keyset checks, so callers should treat it as part of parser output, not just bookkeeping.
