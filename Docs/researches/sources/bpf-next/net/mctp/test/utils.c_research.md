# Research: sources/bpf-next/net/mctp/test/utils.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mctp/test/utils.c`
- Purpose: mock MCTP netdevice/route/socket test scaffolding.
- Important symbols: `mctp_test_create_dev*`, `mctp_test_create_route_{direct,gw}`, `mctp_test_dst_setup`, skb constructors, `mctp_test_bind_run`.
- Dependencies: netdevice registration, core MCTP device attachment, direct manipulation of `net->mctp.routes`.
- Integration role: reusable infrastructure for route/socket KUnit suites; simulates TX by queueing skbs.
- Risks: helpers bypass some production APIs by writing route lists directly and mutating `mdev->addrs`; good for unit tests, not representative of all runtime invariants.
- Study notes: test routes default to `RTN_UNSPEC` and custom output; `mctp_test_dst_setup` infers source EID from first configured device address.
