# Research: sources/bpf-next/net/core/dev.h

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/dev.h`
- Purpose: internal `net/core` header for netdevice management, locking, address/rx-mode helpers, queue config, NAPI configuration, and per-device runtime tunables that are not part of broader public headers.
- Important symbols: `sd_flow_limit` and `netdev_flow_limit_table_len` for flow-limit bookkeeping; scoped lock iteration helpers like `for_each_netdev_lock_scoped`; name management via `netdev_name_node`; MTU/carrier/group/proto-down/XDP change entry points; inline setters for GSO/GRO limits and NAPI timing/threading knobs.
- Concurrency model: many fields are explicitly accessed locklessly and paired with `READ_ONCE` / `WRITE_ONCE`; `netif_set_up()` conditionally takes `netdev_lock()` depending on `netdev_need_ops_lock()`. The scoped iteration macros rely on cleanup handlers from `<linux/cleanup.h>`.
- Integration role: this is the glue header shared by `dev_api.c`, `dev_ioctl.c`, `dev_addr_lists.c`, and other `net/core` code paths. It centralizes declarations for deferred RX mode sync, name changes, hwtstamp helpers, queue lease/memory-provider hooks, and NAPI-wide config propagation.
- Configuration gates: `CONFIG_PROC_FS`, `CONFIG_NET_SHAPER`, `CONFIG_DEBUG_NET`, and `CONFIG_BPF_SYSCALL` switch between real implementations and stubs.
- Risks/study notes: the inline bulk setters for NAPI config iterate over `max(num_rx_queues, num_tx_queues)` and write `netdev->napi_config[i]`, so correctness depends on that array being provisioned for the max queue count. Several APIs are “ops lock compatible” variants, suggesting an ongoing migration in netdevice locking semantics.
