# Research: sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_kunit.c

Source group: `group-002596-b550f79cd70d`
Grouped report: `Docs/researches/groups/group-002596-b550f79cd70d_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_kunit.c`
- Purpose: broad KUnit suite for encoding, rule construction, insertion/removal packing, counter I/O, lookup chaining, and key filtering.
- Important symbols: the test scaffolding mirrors platform callbacks and exposes global observation points such as `test_updateaddr`, `test_move_*`, and `test_hw_cache`; `test_vcap_xn_rule_creator()` is the main size-driven rule factory for packing tests; suites are split by concern (`Encoding`, `Rule_Insert`, `Rule_Remove`, `Rule_Counter`, `Support`, `Full_Rule`, `Rule_Value`, `Rule_Enable`).
- Dependencies: same generated test model as the debugfs suite, plus direct inclusion of internal helpers because `vcap_api.c` conditionally includes this file under `CONFIG_VCAP_KUNIT_TEST`.
- Integration role: validates the nontrivial invariants of the core algorithm: iterator math, typegroup insertion, endian conversion, rule ordering by size/priority, move offsets, and chain enable semantics.
- Risks: tests confirm current behavior, including some quirks, rather than proving intent; placeholder logic such as incomplete actionset verification is not meaningfully stressed; because the callbacks invert mask words, anyone reading expected values must keep the logical-vs-HW mask convention straight.
- Study notes: this file is the best place to understand packing rules. The expected stream words show exactly how field offsets and typegroups interact, and the insertion/deletion tests explain why larger rules are sorted earlier and why deletion sometimes triggers block moves.
