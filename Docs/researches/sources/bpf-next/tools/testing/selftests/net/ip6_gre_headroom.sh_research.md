# Research: sources/bpf-next/tools/testing/selftests/net/ip6_gre_headroom.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ip6_gre_headroom.sh`
- Purpose: regression smoke test that the first mirrored packet through IPv6 GRE-like devices has sufficient skb headroom and does not panic.
- Important symbols/configuration:
  - Builds local topology with `h1/swp1` and `h3/swp3`, plus `vrf` device `vh3`.
  - Creates two tunnel devices: `er6` (`ip6erspan`) and `gt6` (`ip6gretap`).
  - `test_headroom()` attaches a `tc matchall` ingress filter on `swp1` with `mirred egress mirror dev $tundev`, sends one ping, deletes filter, and treats “no panic” as pass.
- Dependencies/integration:
  - Uses `tc`, `ip`, `ping`; no `lib.sh`.
  - Pure shell smoke test; no explicit packet inspection.
- Risks/notes:
  - This is crash-oriented, not assertion-rich; a silent functional bug that does not panic could pass.
  - Device teardown assumes setup completed enough for names to exist.
