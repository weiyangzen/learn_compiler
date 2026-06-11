# Research: sources/bpf-next/tools/net/ynl/tests/rt-addr.c

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/rt-addr.c`
- Purpose: dump test for route-address family, verifying IPv4/IPv6 addresses configured by the wrapper are visible through YNL.
- Important symbols: `rt_addr_print()`, generated request alloc/free, `_hdr.ifa_index`, binary attribute length checks on `address`.
- Dependencies: `ynl.h`, `<arpa/inet.h>`, `<net/if.h>`, generated `rt-addr-user.h`.
- Integration role: validates binary-address parsing and dump iteration against known nsim0 addresses.
- Risks/study notes: test correctness depends on wrapper script configuring exactly the expected addresses and lengths; only validates address bytes, not full attribute sets.
