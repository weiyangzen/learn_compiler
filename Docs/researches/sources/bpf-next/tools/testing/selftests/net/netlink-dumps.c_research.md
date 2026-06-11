# Research: sources/bpf-next/tools/testing/selftests/net/netlink-dumps.c

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netlink-dumps.c`
- Purpose: kselftest harness for netlink dump edge cases: extended ACK extraction, buffer exhaustion during dumps, and socket close during in-progress generic-netlink dumps.
- Important symbols/configuration: `struct ext_ack`; parser `nl_get_extack()`; handcrafted request blobs `dump_neigh_bad` and `dump_policies`; tests `dump_extack`, `test_sanity`, `close_in_progress`, `close_with_ref`.
- Dependencies: `kselftest_harness.h`, `ynl.h`, raw netlink sockets, Linux netlink/genetlink headers, mqueue syscalls.
- Integration role: low-level ABI validation for control-plane behavior, especially strict checking and extack delivery under dump pressure.
- Risks: uses packed static request structs, so layout assumptions matter; `close_with_ref` intentionally mixes mqueue notification and a netlink fd in `sigevent`, which is subtle and kernel-behavior-specific.
- Study notes: `dump_extack` intentionally sends enough bad dump requests to trigger `ENOBUFS`/`EBUSY` before asserting eventual `EINVAL` extacks with a precise bad-attribute offset.
