# Research: sources/bpf-next/tools/testing/selftests/net/tcp_port_share.c

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_port_share.c`
- Purpose: kselftest-harness coverage for TCP bind bucket / ephemeral port reuse behavior after blocking and disconnect scenarios.
- Important symbols/config: fixed `DST_PORT = 30000`, `SRC_PORT = 40000`; `FIXTURE_VARIANT`s cover IPv4 and IPv6 with multiple source/bind addresses; `FIXTURE_SETUP` unshares a netns, brings up loopback, assigns IPv6 addresses, and shrinks `ip_local_port_range` to a single port.
- Helpers: `disconnect()` uses `connect(AF_UNSPEC)`; `getsockname_port()` abstracts IPv4/IPv6 local port extraction; `make_inet_addr()` formats both sockaddr contents and printable strings.
- Tests: `can_reuse_port_after_bind_and_close` proves a blocked ephemeral port becomes reusable once the blocking bind socket closes; `port_block_after_disconnect` verifies that an auto-bound port remains blocked after disconnect plus explicit bind on the same socket.
- Dependencies: `kselftest_harness.h` macros (`FIXTURE`, `TEST_F`, `ASSERT_*`, `EXPECT_*`), `IP_BIND_ADDRESS_NO_PORT`, and shelling out to `ip` via `system()` inside setup.
- Risks/study notes: setup configures only IPv6 loopback aliases explicitly, but IPv4 tests rely on 127/8 loopback behavior; the tests are narrowly scoped to kernel port-sharing semantics, not general TCP reconnect behavior.
