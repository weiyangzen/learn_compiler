# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower.sh`
Purpose: large flower classifier match suite covering L2, IPv4, VLAN PCP/VID, TOS/TTL, indev, MPLS fields, MPLS LSE-depth matching, and ERSPAN options.

Important symbols/configuration: each test installs one or more flower rules on `$h2 ingress`, sends crafted packets with `mausezahn`, and verifies only the intended rule hits. Helpers like `mpls_lse()` build raw MPLS label stack entries; `match_erspan_opts_test()` creates ERSPAN tunnels and matches decapsulated metadata via `erspan_opts`.

Dependencies: `tc_common.sh`, `lib.sh`, tc offload support, MPLS/ERSPAN kernel capabilities, tunnel helpers from `lib.sh`.

Integration role: primary match-coverage file for flower parsing across many protocols and encapsulations.

Risks/study notes: some tests intentionally use `action continue` so counters are observable without dropping traffic; MPLS/ERSPAN subtests are capability-gated and should be read as optional surfaces.
