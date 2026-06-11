# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_mpath_seed.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_mpath_seed.sh`
Purpose: tests the global IPv4 multipath hash seed interface and its effect on nexthop-group member selection.

Important symbols/configuration: `nexthops_create()` builds 10-member IPv4 and IPv6 nexthop groups with `hw_stats on`; `probe_nh()` snapshots per-member packet counters via JSON/jq and infers the active nexthop index; `test_mpath_seed()` sweeps 100 seeds and ensures all 10 members get hit; `test_mpath_seed_stability()` verifies repeated use of the same seed yields the same selected member.

Dependencies: `lib.sh`, `ip nexthop`, `jq`, `mausezahn`, sysctl access to `net.ipv4.fib_multipath_hash_seed`.

Integration role: covers the user-facing control surface for multipath hash seeding and verifies both set/get behavior and deterministic selection.

Risks/study notes: IPv6 traffic is still controlled through the IPv4 hash-seed sysctl, matching current kernel interface naming; active-member detection uses a threshold of `> 8` packets, so traffic volume assumptions are built in.
