# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/lag_conf.c

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/lag_conf.c`
- Purpose: manages firmware synchronization for offloaded LAG/bond groups, including batch updates, removal, retransmission, and netdev-event-driven state tracking.
- Important symbols/configuration:
  - Control flags: `NFP_FL_LAG_*`, port state bits `NFP_PORT_LAG_*`.
  - `struct nfp_flower_cmsg_lag_config` is the control-message payload ABI.
  - `struct nfp_fl_lag_group` tracks one bond master’s assigned firmware group ID, instance, dirty/offloaded/remove state, and slave count.
  - Batch/version constants: group ID range 1..31, `NFP_FL_LAG_DELAY`, retransmit queue limit.
- Dependencies:
  - Relies on flower control-message transport, representor port IDs, notifier info for bond upper/lower state changes, and delayed work.
- Integration role:
  - Supplies pre-LAG action metadata for flow offload and keeps firmware bond membership aligned with kernel bond topology/state.
  - Handles firmware “unprocessed/resend/sync” backpressure protocol through stored retransmit skbs.
- Risks:
  - Correctness depends on synchronized view of bond membership vs delayed work; code explicitly revalidates slave composition before offload.
  - Limited group ID space and retransmit queue size can constrain large or unstable environments.
  - Batch version semantics are firmware-specific; low-bit handling is non-obvious.
- Study notes:
  - `nfp_fl_lag_do_work()` is the main state machine.
  - `nfp_flower_lag_unprocessed_msg()` shows the reverse control protocol when firmware asks for replay or full resync.
