# Research: sources/bpf-next/drivers/net/ipa/ipa_endpoint.h

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_endpoint.h`
- Declares endpoint naming, configuration, and runtime state shared across the IPA driver; this header is the contract between endpoint management and higher layers like modem/netdev, power management, and setup code.
- Important symbols: `enum ipa_endpoint_name` defines the AP/modem logical endpoints; `struct ipa_endpoint_tx`, `struct ipa_endpoint_rx`, and `struct ipa_endpoint_config` encode per-endpoint hardware policy; `struct ipa_endpoint` carries resolved runtime state including `channel_id`, `endpoint_id`, `netdev`, and RX replenish state.
- Study notes: `IPA_AGGR_GRANULARITY`, `IPA_MTU`, `IPA_ENDPOINT_MAX`, and replenish flags are compile-time assumptions used in `ipa_main.c` build checks and in endpoint programming; many behaviors depend on union members being interpreted strictly by `toward_ipa`.
