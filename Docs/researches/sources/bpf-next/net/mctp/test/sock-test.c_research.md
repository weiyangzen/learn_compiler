# Research: sources/bpf-next/net/mctp/test/sock-test.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mctp/test/sock-test.c`
- Purpose: KUnit coverage for socket-layer behavior, especially extended addressing and bind conflict rules.
- Important symbols: `mctp_test_sock_sendmsg_extaddr`, `mctp_test_sock_recvmsg_extaddr`, parameterized bind-conflict tests, `mctp_test_bind_invalid`.
- Dependencies: static stub redirection for `mctp_local_output`, helpers from `utils.h`, kernel socket helpers.
- Integration role: validates AF_MCTP user API semantics separately from deeper routing/reassembly tests.
- Risks: tests assume default net is `1`; failures in shared helper cleanup could contaminate later bind-conflict assertions.
- Study notes: extended-address tests show how `addr_ext` switches sendmsg/recvmsg to use `sockaddr_mctp_ext` and `mctp_skb_cb` link-layer metadata.
