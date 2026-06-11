# Research: sources/bpf-next/net/mctp/test/utils.h

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mctp/test/utils.h`
- Purpose: declarations and small test-only structs shared by MCTP KUnit suites.
- Important symbols: `struct mctp_test_dev`, `struct mctp_test_route`, `struct mctp_test_bind_setup`, helper prototypes, `MCTP_DEV_TEST_MTU`.
- Dependencies: MCTP core headers and KUnit.
- Integration role: common ABI for route/socket tests.
- Risks: mirrors internal assumptions about `struct mctp_route` and `struct mctp_dev`; upstream internal changes can ripple here.
- Study notes: `mctp_test_bind_setup` encodes both bind and optional connect peer, which directly maps to the AF_MCTP bind/connect interaction rules under test.
