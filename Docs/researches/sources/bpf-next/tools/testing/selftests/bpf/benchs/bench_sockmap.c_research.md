# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_sockmap.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_sockmap.c`
- Purpose: benchmarks sockmap forwarding modes for RX (`BPF_SK_SKB_STREAM_VERDICT`) and TX (`BPF_SK_MSG_VERDICT`) paths using a four-socket topology and end-to-end byte verification.
- Important symbols: `enum SOCKMAP_ARG_FLAG`, RX/TX mode macros, `ctx` socket aliases (`c1/p1/c2/p2/sfd`), `create_sockets()`, `setup_rx_sockmap()`, `setup_tx_sockmap()`, `producer()`, `consumer()`, `measure()`, and `bench_sockmap`.
- Dependencies/integration: uses `bench_sockmap_prog.skel.h`, `bpf_util.h`, stream sockets, `sendfile()`, libbpf attach/map-update APIs, and bench-thread affinity requirements.
- Risks/study notes: requires exactly `-c 2 -p 1 -a`; consumer 1 is only used in the normal RX reserve-proxy path. `set_non_block()` is named as if it accepted “blocking”, but `true` actually sets `O_NONBLOCK`. Parsing uses GCC range-case syntax.
