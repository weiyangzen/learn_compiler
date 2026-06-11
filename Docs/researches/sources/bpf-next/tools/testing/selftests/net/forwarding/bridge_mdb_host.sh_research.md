# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_mdb_host.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_mdb_host.sh`
Small regression test for host MDB entries on `port br0`, verifying add/show/delete for MAC, IPv4, and IPv6 multicast groups via `do_mdb_add_del`. It is tightly scoped, depends only on `lib.sh` and `bridge mdb`, and is useful as the simplest host-entry smoke test; risk is mostly output parsing via `grep` rather than structured inspection.
