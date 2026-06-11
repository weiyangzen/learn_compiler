# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_zones_many.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_zones_many.sh`
- Purpose: measures insertion throughput for many otherwise-identical conntrack entries separated by distinct zones, both via packet path and via `conntrack -I`.
- Important symbols/configuration: `zones=2000` (reduced on slow machines); nft `inet raw` table has a `rndzone` map and an output rule `ct zone set numgen inc mod 65536 map @rndzone`; two benchmark-like functions `test_zones()` and `test_conntrack_tool()`.
- Dependencies: `lib.sh`, `nft`, `socat`, optionally `conntrack`; uses millisecond timestamps via `date +%s%3N`.
- Integration role: more of a scale/perf sanity test than a semantic correctness test, ensuring the kernel accepts many tuple-colliding entries when zones differ.
- Risks: output is performance-oriented and environment-sensitive; if `conntrack` tool is absent the second half skips; the packet-path test sends UDP to localhost with fixed source port, so failures likely indicate conntrack/zone handling rather than routing.
- Study notes: useful for understanding zone assignment with `numgen`; the distinction between packet-path insertion and ctnetlink insertion is explicit.
