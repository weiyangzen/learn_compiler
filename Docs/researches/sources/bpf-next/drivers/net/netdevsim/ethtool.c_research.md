# Research: sources/bpf-next/drivers/net/netdevsim/ethtool.c

Source group: `group-002689-d345d0468d85`
Grouped report: `Docs/researches/groups/group-002689-d345d0468d85_research.md`

## `sources/bpf-next/drivers/net/netdevsim/ethtool.c`
- Purpose: ethtool feature simulation for netdevsim, including pause settings/stats, coalesce, ring params, channel counts, FEC config/stats, and PHC timestamp info, with some knobs exposed via debugfs.
- Important symbols: `nsim_get_pause_stats/get_pauseparam/set_pauseparam()` operate on simulated pause state; `nsim_get/set_coalesce()` and `nsim_get/set_ringparam()` memcpy stored state; `nsim_get/set_channels()` synchronize queue counts with `netif_set_real_num_queues()` and wake peers if linked; `nsim_get/set_fecparam()` and `nsim_get_fec_stats()` simulate FEC capability/state; `nsim_get_ts_info()` returns a mock PHC index; `nsim_ethtool_init()` installs ops and creates debugfs controls.
- Dependencies: ethtool core structs and ops, queue-management helpers, RCU for peer access, debugfs, mock PHC helper, constants from `netdevsim.h`.
- Integration role: provides controllable ethtool surface area for testing kernel ethtool plumbing against a software-only netdevice.
- Risks: state is mostly shallow copies with little validation, intentionally unlike real hardware; `set_channels()` mutates actual queue counts and can affect linked peers’ transmit wake behavior; ring and FEC capabilities are synthetic and only as faithful as needed for tests.
- Study notes: this file is mainly a state container plus ethtool callbacks. Debugfs `get_err` and `set_err` are useful for forced failure-path testing.
