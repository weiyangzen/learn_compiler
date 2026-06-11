# Research: sources/bpf-next/tools/testing/selftests/net/tap.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tap.c`
- Purpose: kselftest-harness test for macvtap/TAP packet handling, including valid virtio-net packets and a crafted invalid Ethernet-protocol case that should be rejected with `EINVAL`.
- Important symbols/config: fixed device names `xmacvtap0`/`xdummy0`, source/dest MACs, `TEST_PACKET_SZ`, and low-level rtnetlink builders (`rtattr_add*`, `dev_create`, `dev_delete`).
- Core implementation: `FIXTURE_SETUP` creates a dummy lower device and a macvtap on top of it, opens `/dev/tap<ifindex>`, and attaches with `TUNSETIFF`. Packet builders synthesize virtio headers, Ethernet, IPv4, and UDP checksums; three tests write those packets to the TAP FD.
- Dependencies/integration: depends on `kselftest_harness.h`, Linux rtnetlink/macvtap/tun APIs, and `/dev/tap*` access. This is a direct user/kernel ABI exerciser rather than a shell-based netns test.
- Risks/study notes: `opentap()` uses `strcpy` into `ifr.ifr_name` and assumes `devname` fits; `dev_create()` checks only send success, not rtnetlink ACK payload contents; crafted packet helpers are precise ABI fixtures worth studying for virtio/TAP expectations.
