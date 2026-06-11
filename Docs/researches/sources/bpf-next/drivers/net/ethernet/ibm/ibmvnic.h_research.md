# Research: sources/bpf-next/drivers/net/ethernet/ibm/ibmvnic.h

Source group: `group-002475-e9214b8c0c86`
Grouped report: `Docs/researches/groups/group-002475-e9214b8c0c86_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ibmvnic.h`
Purpose: protocol and driver private ABI header. It defines CRQ/sCRQ message formats, capability/command enums, queue/buffer structs, reset/state enums, and the central `ibmvnic_adapter` state container used by `ibmvnic.c`.

Important symbols/configuration:
- Global constants: `IBMVNIC_MAX_QUEUES`, `IBMVNIC_MAX_IND_DESCS`, `IBMVNIC_SAFE_IND_DESC`, `IBMVNIC_TSO_BUF_SZ`, `IBMVNIC_TSO_BUFS`, `IBMVNIC_LTB_SET_SIZE`, `MAX_MAP_ID`.
- Wire-format structs/unions: `union ibmvnic_crq`, `union sub_crq`, `struct ibmvnic_login_buffer`, `struct ibmvnic_login_rsp_buffer`, `struct ibmvnic_query_ip_offload_buffer`, `struct ibmvnic_statistics`.
- Descriptor types/flags: `IBMVNIC_TX_DESC`, `IBMVNIC_HDR_DESC`, `IBMVNIC_HDR_EXT_DESC`, RX checksum/VLAN flags, TX offload flags.
- Protocol enums: `enum ibmvnic_commands`, `enum ibmvnic_capabilities`, `enum ibmvnic_rc_codes`, `enum ibmvnic_reset_reason`, `enum vnic_state`.
- Driver runtime objects: `ibmvnic_crq_queue`, `ibmvnic_sub_crq_queue`, `ibmvnic_rx_pool`, `ibmvnic_tx_pool`, `ibmvnic_long_term_buff`, `ibmvnic_adapter`.

Dependencies/integration:
- Pulls in Linux types/macros implicitly from C users; many layouts are `__packed __aligned(8)`, so this file is effectively part of the VIOS/firmware ABI.
- `ibmvnic_adapter` embeds Linux kernel primitives directly: `completion`, `mutex`, `spinlock_t`, `tasklet_struct`, `work_struct`, `delayed_work`, `cpumask_var_t`, `DECLARE_BITMAP`.

Risks:
- ABI sensitivity is high: changing packed struct fields, alignment, enum values, or descriptor flag bits would affect firmware communication.
- Several constants are coupled to implementation comments and buffer math (`IBMVNIC_IO_ENTITLEMENT_DEFAULT`, LTB sizing comments, `IBMVNIC_IND_MAX_ARR_SZ`).
- `struct ibmvnic_rx_buff_add_desc` uses a 24-bit bitfield in a packed struct; endian/layout assumptions deserve caution.

Study notes:
- Treat this as the protocol map for the `.c` file.
- `ibmvnic_adapter` is the best index for understanding driver subsystems because it groups queues, pools, negotiated capabilities, reset bookkeeping, and completions in one place.
