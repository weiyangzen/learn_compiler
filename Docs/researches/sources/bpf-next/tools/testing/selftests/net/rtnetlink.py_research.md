# Research: sources/bpf-next/tools/testing/selftests/net/rtnetlink.py

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/rtnetlink.py`
- Purpose and role: Python kselftest checking rtnetlink multicast-address dump behavior, specifically that at least one interface exposes the IPv4 all-hosts multicast address.
- Important symbols and dependencies: `RtnlAddrFamily` from `lib.py`, `dump_mcaddr_check()` calling `getmulticast(..., dump=True)`, and `ksft_run`/`ksft_ge`/`ksft_exit` wrappers.
- Risks and study notes: narrow API-level assertion, but useful as a sanity check for multicast address dump wiring. The expected observable is minimal: loopback should be sufficient.
