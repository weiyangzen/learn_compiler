# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/udpclash.c

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/udpclash.c`
- Purpose: concurrent UDP sender that creates many same-tuple packets to exercise conntrack clash resolution under insertion races.
- Important symbols/configuration: `THREAD_COUNT 128`; one nonblocking UDP socket bound to ephemeral local address; global spin variable `wait`; `thread_main()` sends `"foo"` simultaneously; `run_test()` joins threads and counts echoed replies.
- Dependencies: pthreads and standard sockets.
- Integration role: stress helper for NAT/conntrack tests where parallel same-flow packets should not collapse incorrectly or lose replies.
- Risks: busy-spin on `wait` is CPU-heavy; `sendto()` failure in a thread calls `exit(111)` from the whole process; timeout loop is crude; success depends on an external echoing peer.
- Study notes: validates reply source address/port as well as reply count, which makes it more than a raw packet-flood tool.
