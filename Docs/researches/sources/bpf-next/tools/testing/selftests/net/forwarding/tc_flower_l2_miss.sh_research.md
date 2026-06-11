# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower_l2_miss.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower_l2_miss.sh`
Purpose: tests the flower `l2_miss` key on bridge egress for unknown/known unicast, registered/unregistered multicast, link-local multicast, and broadcast.

Important symbols/configuration: bridge `br1` with tc attached to `$swp2 egress`; unicast test toggles an FDB entry, multicast tests toggle MDB entries, and link-local multicast/broadcast verify expected `l2_miss` semantics. `test_l2_miss_multicast()` temporarily enables bridge multicast querier behavior and configures `$swp2` as a multicast router port.

Dependencies: `lib.sh`, `tc_common.sh`, `bridge fdb/mdb` commands, `mausezahn`.

Integration role: validates bridge forwarding database state is surfaced correctly to tc matching.

Risks/study notes: multicast registration tests depend on querier timing (`sleep 10`); link-local multicast intentionally remains miss-classified because MDB registration is not involved.
