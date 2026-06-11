# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/selftest.h

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/selftest.h`
Small interface header defining the selftest result ABI used by the driver: `struct ef4_loopback_self_tests`, `EF4_MAX_PHY_TESTS`, and `struct ef4_self_tests`. It exposes the synchronous selftest entrypoint plus async start/cancel/work helpers, and the RX loopback validator used by `rx.c`. Integration-wise, this is the contract between ethtool/selftest orchestration and per-subsystem implementations. Study note: result fields use `1/-1/0` status semantics rather than booleans for non-counter tests.
