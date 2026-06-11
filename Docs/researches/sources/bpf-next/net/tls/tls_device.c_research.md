# Research: sources/bpf-next/net/tls/tls_device.c

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tls/tls_device.c`
Implements NIC TLS offload orchestration for TX and RX: attaching contexts to devices, maintaining per-record metadata for retransmit/resync, integrating with socket destruction, handling `NETDEV_DOWN`, and coordinating fallback when hardware offload degrades. Key objects are the global offload lists/locks, `tls_offload_context_tx/rx`, record tracking via `records_list`, and lifecycle functions such as `tls_set_device_offload()`, `tls_set_device_offload_rx()`, `tls_device_sk_destruct()`, and `tls_device_down()`.

Dependencies span TCP internals, netdevice notifiers, TLS core context/state, and device driver callbacks in `tlsdev_ops`. Risks/study notes: this is heavily concurrency-sensitive code with mixed RCU, spinlocks, rwsems, workqueues, and refcounts; the most important areas are offload attach/detach ordering, `NETDEV_DOWN` degradation semantics, record-sequence resync logic, and correctness of freeing contexts only after all in-flight packet and driver references are impossible.
