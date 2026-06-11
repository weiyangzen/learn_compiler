# Research: sources/bpf-next/tools/testing/selftests/net/ipv6_fragmentation.c

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ipv6_fragmentation.c`
- Purpose: focused regression test for a historical IPv6 UDP fragmentation bug where oversized sends returned `EMSGSIZE` instead of fragmenting.
- Important symbols/configuration:
  - `setup()` unshares a net namespace, lowers loopback MTU to `1500`, and brings `lo` up.
  - `main()` sends an `8192`-byte UDP datagram to `::1:9` with `sendmsg()`, retrying on `EADDRNOTAVAIL` until link-local setup is ready.
- Dependencies/integration:
  - Uses `kselftest.h`.
  - Self-contained; no shell harness shown here.
- Risks/notes:
  - Very narrow by design: pass criterion is successful oversized UDP send on loopback after MTU reduction.
  - Regression context in comments is valuable study material; implementation intentionally stays minimal.
