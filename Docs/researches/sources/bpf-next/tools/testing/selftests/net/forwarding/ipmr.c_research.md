# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ipmr.c

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipmr.c`
Purpose: kselftest C fixture for IPv4 multicast routing socket/netlink APIs, covering VIF/MFC add-delete, proxy mode, flush, and namespace/device teardown edge cases; important symbols are the `FIXTURE(ipmr)`, `FIXTURE_VARIANT(ipv4)`, `nl_sendmsg_mfc()`, and tests around `MRT_*` setsockopts plus `RTM_{NEW,DEL}ROUTE`; dependencies are Linux multicast routing UAPI headers and `kselftest_harness.h`, with integration through an isolated netns and a throwaway veth pair; visible risks/study notes: only an IPv4 variant is present in this prompt, `ASSERT_LT(0, self->raw_sk)` rejects fd `0` even though that would still be valid, and several assertions rely on `system("cat ... | grep")` shelling out to `/proc`.
