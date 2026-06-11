# Research: sources/bpf-next/tools/testing/selftests/net/so_netns_cookie.c

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/so_netns_cookie.c`
- Purpose: checks that `SO_NETNS_COOKIE` returns a nonzero namespace-unique cookie and changes after `unshare(CLONE_NEWNET)`.
- Important symbols/configuration: opens one TCP socket before and one after `unshare`, calls `getsockopt(SO_NETNS_COOKIE)`, then rejects zero or identical cookies.
- Dependencies/integration: pure libc/syscall test; locally defines `SO_NETNS_COOKIE` when headers are old.
- Risks/study notes: very focused ABI regression check; success depends on kernel support, not on network setup.
