# Research: sources/bpf-next/tools/testing/selftests/net/stress_reuseport_listen.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/stress_reuseport_listen.c`
- Purpose: stress utility that binds many IPv6 `SO_REUSEPORT` listeners on port 443 across many VIPs, then measures `listen()` time for all sockets.
- Important symbols/config: `IP6_LADDR_START="2401:dead::1"`, `IP6_LPORT=443`, globals `nr_vips` and `nr_socks_per_vip`. `bind_reuseport_sock6()` increments `sa6.sin6_addr.s6_addr32[3]` per VIP.
- Core implementation: allocates an FD array of size `nr_vips * nr_socks_per_vip`, creates/binds all sockets first, then times the `listen()` loop using `CLOCK_MONOTONIC`.
- Dependencies/integration: standalone helper invoked by the companion shell wrapper in a namespace with `ip_nonlocal_bind=1`; uses libc networking and GNU `error()` for fatal exits.
- Risks/study notes: no overflow checks around `nr_vips * nr_socks_per_vip`; timing print divides by `NSEC_PER_USEC` but labels output as a single fractional field, so the formatting is coarse rather than a strict `sec.usec` conversion.
