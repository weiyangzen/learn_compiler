# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_nat_zones.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_nat_zones.sh`
- Purpose: validates conntrack zones plus NAT source-port reallocation when many clients share identical addresses and source ports but are isolated by per-interface policy routing and per-interface conntrack zones.
- Important symbols/configuration: `maxclients` defaults to `100` and drops on slow machines; gateway namespace `gw`, server `srv`, many clients `cl1..clN`; nft `inet raw` table uses `iiftomark` and `iiftozone` maps plus dynamic sets `inicmp`, `inflows`, `inflows6`.
- Dependencies: `lib.sh`, `nft`, `conntrack`, `ip`, optionally `socat`; also raises neighbor GC sysctls to sustain many namespaces/neighbors.
- Integration role: stress-style functional test for interaction among fwmark policy routing, ct zones, NAT masquerade, and flow accounting under tuple collisions.
- Risks: scale-sensitive and timing-sensitive; lots of dynamic namespace/device creation; one line uses `echo` piped into `ip -batch`, so failures can be harder to localize; a failed ping/connect may cascade into misleading counter failures.
- Study notes: the nft program is the key artifact here: `ct original zone set meta iifname map @iiftozone`, `meta mark set ...`, and `ct mark set meta mark` on postrouting/reply path show how the gateway keeps same-address clients separate.
