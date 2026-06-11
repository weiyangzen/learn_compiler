# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/key-management.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/key-management.c`
- Purpose: broad TCP-AO management test suite covering key add/delete semantics, current/rnext selection, listen vs established socket behavior, VRF matching, algorithm/maclen coverage, repair restrictions, and rotation/rollover flows.
- Important symbols/config: `SECOND_PASSWORD`, `test_vrf_ifindex=200`, `test_vrf_tabid=42`, `struct test_key`, `struct key_collection`, algorithm list `test_algos[]`, and many helpers around `TCP_AO_ADD_KEY`, `TCP_AO_DEL_KEY`, `TCP_AO_INFO`, and `TCP_AO_GET_KEYS`.
- Core implementation: builds randomized or patterned key collections, populates sockets with matching and non-matching keys, drives client/server traffic through synchronized phases, and verifies both key material (`verify_keys()`) and per-key/per-socket counters (`verify_counters()`).
- Dependencies/integration: this is the heaviest `aolib` consumer, using namespace/VRF helpers, netstat, tracing, repair gating, routing, and counter APIs. Server and client threads coordinate multi-stage scenarios through `synchronize_threads()`.
- Risks/study notes: very stateful and mutation-heavy; understanding requires tracking which side owns `sndid` vs `rcvid`, and when `used_on_client_tx` / `used_on_server_tx` flags are set. Some paths are marked `FAULT_FIXME`/`test_xfail`, documenting known kernel behavior gaps rather than strict regressions.
