# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_uld.c

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_uld.c`
- Purpose: core registration/attachment framework for Chelsio upper-layer drivers (RDMA, iSCSI, crypto, TLS, etc.), including SGE queue allocation, IRQ setup, lifecycle, and exported registration APIs.
- Important symbols: `uldrx_handler()` dispatches received CPLs to ULD callbacks and handles `CPL_FW4_MSG` encapsulation; `cfg_queues_uld()` computes RX/CIQ topology; `alloc_uld_rxqs()` / `setup_sge_queues_uld()` and `setup_sge_txq_uld()` allocate SGE resources; `uld_init()` fills `struct cxgb4_lld_info`; `uld_attach()` calls the ULD’s `add()` callback; `cxgb4_uld_alloc_resources()` is the end-to-end attach pipeline; exported APIs are `cxgb4_register_uld()` and `cxgb4_unregister_uld()`.
- Dependencies: global `adapter_list`, `uld_list`, `uld_mutex` (declared elsewhere), SGE alloc/free routines, MSI-X management, firmware params, offload capability helpers (`is_offload`, `is_pci_uld`), notifier registration, and ULD callback ABI from `cxgb4_uld.h`.
- Integration role: this is the adapter-side plugin system for all Chelsio offload stacks; it owns per-ULD queue provisioning and publishes low-level hardware/resource info through `cxgb4_lld_info`.
- Risks: many staged allocation paths with unwind logic; queue counts are topology-sensitive and depend on online CPUs/ports; kTLS enable/disable places adapter-wide restrictions and checks ongoing ULD usage via TID counters; txq sharing for `CXGB4_TX_OFLD` uses reference counting and must stay balanced.
- Study notes: if researching any Chelsio offload protocol, this file is the first place to understand how that ULD gets resources and callbacks.
