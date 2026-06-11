# Research: sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-switchdev.h

Source group: `group-002665-50a5d90eb45c`
Grouped report: `Docs/researches/groups/group-002665-50a5d90eb45c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-switchdev.h`
- Purpose: tiny feature gate for switchdev integration and `offload_fwd_mark` handling.
- Important symbols/config:
  When `CONFIG_TI_K3_AM65_CPSW_SWITCHDEV` is enabled, `am65_cpsw_nuss_set_offload_fwd_mark()` sets `skb->offload_fwd_mark`, and notifier registration functions are declared. Otherwise, inline stubs return `-EOPNOTSUPP` or no-op.
- Dependencies/integration:
  Used by the NUSS RX path to mark bridged-offload packets and by probe/remove paths for switchdev notifier management.
- Risks:
  Behavior changes materially with config; the core driver must tolerate both stub and real implementations.
- Study notes:
  This header is mostly compile-time plumbing, but `offload_fwd_mark` matters for avoiding software bridge re-forwarding of already offloaded traffic.
