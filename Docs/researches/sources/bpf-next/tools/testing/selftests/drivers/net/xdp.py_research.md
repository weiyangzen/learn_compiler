# Research: sources/bpf-next/tools/testing/selftests/drivers/net/xdp.py

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/xdp.py`
Purpose: end-to-end XDP driver selftest suite covering PASS, DROP, TX, tail/head adjustment, qstats accounting, and multi-buffer update constraints. Important symbols: `BPFProgInfo` describes object/section/MTU; `_load_xdp_prog()` attaches native XDP and discovers map IDs; `TestConfig`, `XDPAction`, `XDPStats` encode control/stat map indexes; `_test_*` helpers configure `map_xdp_setup`, exchange UDP with `socat`, and validate data plus BPF/qstats counters. Dependencies: `xdp_native.bpf.o` and `xdp_dummy.bpf.o`, `bpf_map_*` helpers, `EthtoolFamily`, `NetdevFamily`, remote endpoint support, `socat`. Integration role: primary functional coverage for native XDP behavior across driver data paths and stats plumbing. Risks/study notes: many assertions depend on aggregate map counters without resetting maps between subcases; head-adjust logic bails out early based on HDS threshold heuristics rather than proving all combinations.
