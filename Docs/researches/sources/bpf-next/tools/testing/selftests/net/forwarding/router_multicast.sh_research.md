# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_multicast.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_multicast.sh`
Purpose: comprehensive multicast routing selftest for IPv4/IPv6, including installed `(S,G)` routes, RPF failures, and unresolved-route queueing.

Important symbols/configuration: `adf_mcd_start` is required before setup; `create_mcast_sg()` and `delete_mcast_sg()` wrap `mc_cli add/remove`. `mcast_v4/v6()` validate installed route forwarding, `rpf_v4/v6()` validate reverse-path filtering plus trap-to-CPU observation using `skip_hw`, and `unres_v4/v6()` validate kernel unresolved queue behavior that user space resolves via `(*,G)` rules.

Dependencies: `lib.sh`, `tc_common.sh`, `mc_cli`/multicast daemon support via `adf_mcd_start`, `tc flower`, `mausezahn`.

Integration role: bridges multicast routing control-plane behavior with dataplane observation using tc counters.

Risks/study notes: this script depends on asynchronous user-space reaction for unresolved queue tests, so environmental timing matters; the `skip_hw` RPF trap filter is intentionally a no-op on pure software paths.
