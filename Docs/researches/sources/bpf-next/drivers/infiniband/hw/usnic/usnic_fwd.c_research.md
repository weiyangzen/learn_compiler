# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_fwd.c

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_fwd.c`
Purpose: forwarding/control-plane bridge from the RDMA driver to Cisco ENIC devcmd/filter programming. Important symbols: `usnic_fwd_dev_alloc/free`, state mutators (`set_mac`, `add_ipaddr`, `carrier_*`, `set_mtu`), `usnic_fwd_alloc_flow` / `usnic_fwd_dealloc_flow`, and `usnic_fwd_enable_qp` / `disable_qp`; internal helpers serialize ENIC proxy commands and validate filters. Dependencies/integration: depends on ENIC APIs and vNIC devcmd/filter structs, and is used by QP-group state transitions to install steering rules and enable queue pairs. Risks/study notes: flow creation does DMA-coherent TLV marshaling and firmware commands under spinlock, error codes are partially normalized, and deletion deliberately fakes success on unrecoverable firmware cleanup failures.
