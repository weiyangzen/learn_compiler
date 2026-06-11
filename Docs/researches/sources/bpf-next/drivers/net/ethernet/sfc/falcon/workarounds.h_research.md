# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/workarounds.h

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/workarounds.h`
Central catalog of revision-gated hardware workaround predicates. The file is pure configuration logic: `EF4_WORKAROUND_FALCON_A/AB`, always-on `EF4_WORKAROUND_10G`, and bug-specific macros consumed by RX, TX, and PHY code. Integration role is compile-time/readability support so call sites can encode hardware quirks without repeating revision tests. Study note: these macros are simple predicates, so behavior changes are driven entirely by `ef4_nic_rev(efx)` and not by runtime probing.
