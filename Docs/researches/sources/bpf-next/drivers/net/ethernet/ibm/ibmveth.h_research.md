# Research: sources/bpf-next/drivers/net/ethernet/ibm/ibmveth.h

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ibmveth.h`
Purpose: hypervisor ABI definitions, driver constants, buffer/queue structures, and inline hcall wrappers for `ibmveth`.

- Important symbols: hcall wrappers `h_register_logical_lan`, `h_free_logical_lan`, `h_add_logical_lan_buffer(s)`, `h_send_logical_lan`, `h_illan_attributes`, `h_multicast_ctrl`, `h_change_logical_lan_mac`; data structures `struct ibmveth_buff_pool`, `struct ibmveth_rx_q`, `struct ibmveth_adapter`, `struct ibmveth_buf_desc`, `struct ibmveth_rx_q_entry`.
- Configuration: default pool sizes/counts/active flags are file-scope arrays (`pool_size`, `pool_count`, `pool_count_cmo`, `pool_active`); constants define MTU bounds, maximum queue counts, max RX buffers per hcall, and minimal LSO MSS.
- Dependencies: consumed entirely by `ibmveth.c`; relies on Power hypervisor hcall interfaces and VIO device semantics.
- Integration role: defines the software-visible contract with PHYP: buffer descriptors, RXQ entry layout, multicast/filter control flags, and offload capability bits.
- Risks: `pool_size`, `pool_count`, and related arrays are mutable globals in a header, which is unusual but works because only one C file includes it here. Endianness of `ibmveth_buf_desc_fields` is explicitly handled via conditional field ordering; that is ABI-critical.
- Study notes: this header encodes the whole device model. Understanding correlators (`pool << 32 | index`) and RXQ flag bits is essential before reading `ibmveth_poll()`.
