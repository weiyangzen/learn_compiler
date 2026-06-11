# Research: sources/bpf-next/drivers/net/ethernet/ibm/ibmvnic.c

Source group: `group-002475-e9214b8c0c86`
Grouped report: `Docs/researches/groups/group-002475-e9214b8c0c86_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ibmvnic.c`
Purpose: main implementation of the IBM Power virtual NIC driver. It manages CRQ/sCRQ control paths, long-term DMA buffer lifecycle, queue/NAPI/IRQ setup, login/capability negotiation with VIOS, data TX/RX, ethtool/netdev hooks, and reset/failover recovery.

Important symbols/configuration:
- Driver identity/module wiring: `ibmvnic_driver_name`, `MODULE_*`, `ibmvnic_netdev_ops`, `ibmvnic_ethtool_ops`, `ibmvnic_driver`.
- Control-plane sequencing: `ibmvnic_send_crq()`, `send_query_cap()`, `send_request_cap()`, `send_login()`, `ibmvnic_login()`, `ibmvnic_handle_crq()`.
- Queue setup/teardown: `init_crq_queue()`, `init_sub_crqs()`, `init_sub_crq_irqs()`, `release_sub_crqs()`, `reset_sub_crq_queues()`.
- Long-term DMA model: `alloc_long_term_buff()`, `alloc_ltb_set()`, `map_rxpool_buf_to_ltb()`, `map_txpool_buf_to_ltb()`.
- Data path: `replenish_rx_pool()`, `ibmvnic_poll()`, `ibmvnic_xmit()`, `ibmvnic_complete_tx()`.
- Reset/state machine: `do_reset()`, `do_hard_reset()`, `__ibmvnic_reset()`, `ibmvnic_reset()`, `wait_for_reset()`, `adapter_state_to_string()`.

Dependencies/integration:
- Deeply tied to Linux netdev/NAPI/ethtool APIs, DMA API, workqueues/tasklets/completions, CPU hotplug, and Power hypervisor interfaces (`plpar_hcall*`, `vio_*`, `xive_enabled()`).
- Uses protocol/ABI definitions and adapter layout from `ibmvnic.h`.
- Integrates with VIOS via CRQ/sCRQ messages and hypervisor interrupts rather than PCI/MMIO.

Risks:
- Reset/failover logic is intricate: multiple states, `rtnl`, RCU, spinlocks, workqueues, and completions interact; races around open/close/reset are the main maintenance hazard.
- DMA/long-term-buffer reuse is correctness-sensitive: mapping IDs, partial allocation reuse, and special reset cases avoid freeing on communication failure.
- TX/RX queue accounting is subtle: `free_map`, producer/consumer indices, `atomic_t used`, and indirect descriptor batching must stay consistent.
- Protocol parsing depends on endian conversions and buffer offsets from firmware responses; invalid/late responses are explicitly treated as fatal in some paths.

Study notes:
- Read in this order: probe/init (`ibmvnic_probe`, `ibmvnic_reset_init`), capability/login handshake, pool/LTB allocation, then TX/RX fast paths, then reset worker.
- The driver optimizes for persistent DMA mappings instead of per-packet map/unmap; that explains much of the pool/LTB complexity.
- `PARTIALSUCCESS`, `H_CLOSED`, and `H_PARAMETER` are important control-flow cases, not just errors.
