# Research: sources/bpf-next/tools/testing/selftests/net/sk_bind_sendto_listen.c

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/sk_bind_sendto_listen.c`
- Purpose: regression test around TCP Fast Open behavior when a bound IPv6 socket calls `sendto(MSG_FASTOPEN)` before another socket binds/listens on the same port.
- Important symbols/configuration: two `AF_INET6/SOCK_STREAM` sockets with `SO_REUSEADDR`; `fd1` binds and does TFO `sendto()` to `::`:20000, `fd2` binds same address/port, then expects its own TFO `sendto()` to fail before `listen()`.
- Dependencies/integration: plain libc socket APIs and `error()` reporting; likely paired with a kernel selftest harness that checks exit code only.
- Risks/study notes: relies on specific kernel semantics for zero-address IPv6 bind and TFO error behavior; uses `IPPROTO_IP` with IPv6 stream sockets, which is intentional test coverage but non-obvious.
