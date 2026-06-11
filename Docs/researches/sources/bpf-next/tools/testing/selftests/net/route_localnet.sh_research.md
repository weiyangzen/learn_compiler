# Research: sources/bpf-next/tools/testing/selftests/net/route_localnet.sh

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/route_localnet.sh`
- Purpose and role: simple shell checks around `route_localnet=1`, specifically validating ping still works when `arp_announce=2` and `arp_ignore=3`.
- Important symbols and dependencies: ad hoc namespace/veth setup, deletion/recreation of the local `127.0.0.0/8` route, loopback-like addresses on veth, and two test functions `run_arp_announce_test()` / `run_arp_ignore_test()`.
- Risks and study notes: this is lighter-weight than most selftests here; it reports “ok/failed” but does not use kselftest result helpers. Cleanup restores the global local route, so interruption could leave host state altered.
