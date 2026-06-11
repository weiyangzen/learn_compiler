# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_rep.h

Source group: `group-002636-797f109a21f4`
Grouped report: `Docs/researches/groups/group-002636-797f109a21f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_rep.h`
- Purpose: declarations and data structures for EF100 representor support.
- Important symbols/configuration: `struct efx_rep` stores parent PF, netdev, mport/VF index, pseudo-ring indices, default MAE rule, RX queue list/lock, NAPI object, software stats, and devlink port; exports create/destroy/find/init/fini helpers and the representor `net_device_ops`.
- Dependencies: shared `net_driver.h` and TC types from `tc.h`.
- Integration role: this header defines the cross-file contract used by EF100 netdev, MAE/TC, and RX code to manage representor instances.
- Risks: the comment on `efx_ef100_find_rep_by_mport()` explicitly warns that the caller must hold `rcu_read_lock()`; misuse would race against representor teardown.
- Study notes: `struct efx_rep` is the key object to understand representor lifecycle and the intentionally software-backed RX queue model.
