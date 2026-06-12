# Chunk Research: chunk_81de5868ac7c_0002

Source path: `sources/linux/include/linux/bnxt/hsi.h`
Line range: 5293-11301

## Scope

This chunk is the second and final slice of the generated Broadcom NetXtreme BNXT HSI header. It contains wire-format C structs and bitfield constants for HWRM firmware commands, hardware statistics layouts, doorbell/status register formats, and the closing include guard. There is no executable C logic in the chunk.

The range starts inside `struct rx_port_stats_ext`, whose opening fields are above line 5293, then continues through complete command families for port, queue, VNIC, ring, CFA filtering/flow offload, statistics, firmware control, forwarding, temperature, WoL, debug/coredump, NVM, self-test, and low-level doorbell/firmware status structures. The file ends at line 11301 with `#endif /* _BNXT_HSI_H_ */`.

## APIs And Data Defined

All visible APIs are ABI data contracts consumed by BNXT-family drivers when constructing HWRM messages or decoding firmware responses:

- Port and PHY commands: extended port statistics query/clear, loopback and ECN statistics, timestamp query, PHY capability query, I2C/MDIO read/write, LED configure/query/capability, PHY FDR statistics, and MAC capability query.
- Queue/DCB commands: port queue configuration query, queue config/query, PFC enable query/config, priority-to-CoS mapping query/config, CoS-to-bandwidth query/config, DSCP capability and DSCP-to-priority mapping, and PFC watchdog timeout capability/query/config.
- VNIC commands: VNIC allocate/update/free/configure, capability query, TPA query/config, RSS config/query, placement modes, and RSS/COS/LB context allocate/free.
- Ring commands: ring allocate/free/reset, interrupt aggregation capability/query/config, and ring group allocate/free.
- CFA and tunnel offload commands: L2 filter allocate/free/config, RX mask setup, tunnel filter allocate/free, VXLAN encapsulation data records, ntuple filter allocate/free/config, decap filter allocate/free, advanced CFA flow allocate/free/info/stats, VFR allocate/free, EEM capability/config/query/operation, advanced flow management capabilities, and tunnel destination port query/allocate/free.
- Statistics commands and layouts: context stats, extended context stats, PCIe stats v1/v2, generic software/hardware stats, and corresponding stat context allocate/free/query/clear commands.
- Firmware and management commands: firmware reset/status/set-time, structured data set/get, livepatch query/apply, forwarded response execution/rejection, async event forwarding, temperature monitoring, and WoL filter/reason query APIs.
- Debug and NVM commands: direct debug read, debug capability/config, crashdump medium config, coredump list/initiate/retrieve, ring info get, log buffer flush, NVM read/write/modify/find/erase/device-info/dir-entry/update/variable/defrag, and self-test query/execute/IRQ.
- Low-level register data: `dbc_dbc`, `db_push_start`, `db_push_end`, `db_push_info`, `fw_status_reg`, `hcomm_status`, and `HCOMM_STATUS_STRUCT_LOC`.

The chunk also defines sentinel flow IDs: `DEFAULT_FLOW_ID`, `ROCEV1_FLOW_ID`, `ROCEV2_FLOW_ID`, and `ROCEV2_CNP_FLOW_ID`.

## Control Flow

There is no direct runtime control flow. The implied control flow is the HWRM request/response protocol:

1. A driver allocates or stack-initializes an input struct whose first fields are almost always `req_type`, `cmpl_ring`, `seq_id`, `target_id`, and `resp_addr`.
2. The driver sets `flags`, `enables`, IDs, DMA addresses, and typed command payload fields.
3. Firmware DMA-writes or otherwise returns an output struct with `error_code`, echoed request metadata, `resp_len`, command results, and a trailing `valid` byte.
4. Optional command-specific error structs decode firmware extended error payloads.

Resource lifecycles are represented by paired command families rather than code in this file: VNIC/ring/context/filter/encap/EEM/tunnel/NVM and WoL resources commonly have allocate or configure operations paired with free, query, or clear operations. Capability query outputs gate later configuration flags in consuming code.

## State And Data Effects

This chunk defines layouts for mutable device and firmware state but does not mutate state itself.

- Port/PHY state includes counters, FEC/ECN data, timestamping, link/PHY capability bits, LED state, loopback support, I2C/MDIO transceiver access, and PHY FDR windows.
- Queue state covers queue service profiles, PFC/watchdog bits, priority-to-CoS mapping, bandwidth shaping, DSCP mappings, and queue names/profile types.
- VNIC state covers default VNIC selection, VLAN stripping, BD stall, RoCE modes, MRU, ring group bindings, RSS hash key/table DMA addresses, TPA/GRO aggregation flags, placement/HDS modes, and RSS context IDs.
- Ring state covers ring type, backing page table address, length, completion/notification rings, interrupt/coalescing parameters, arbitration, bandwidth limits, stat contexts, DPI, push-buffer index, and reset consumer indices.
- CFA state covers L2/tunnel/ntuple/decap filters, flow IDs/handles, flow counters, action flags, encapsulation records, VXLAN header encoding, mirror VNICs, EEM contexts, and tunnel destination port ownership.
- Firmware/NVM/debug state includes reset and livepatch controls, structured LLDP/DCBX-like data, crashdump/coredump buffers, NVM directory and package updates, NVM variable dimensions/encryption flags, self-test masks, and health/status register locations.

All multi-byte wire fields use explicit endianness types such as `__le16`, `__le32`, `__le64`, `__be16`, and `__be32`; raw byte arrays and packed nested structs are part of the ABI surface.

## Dependencies

- Type dependencies come from earlier lines in this header or kernel headers included before it: `u8`, `u32`, `u64`, `__le16`, `__le32`, `__le64`, `__be16`, `__be32`, and `__packed`.
- Consumers include BNXT Ethernet and RDMA code. Visible references include `sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt.c`, `sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_ethtool.c`, `sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_sriov.c`, `sources/linux/drivers/fwctl/bnxt/main.c`, and `sources/linux/drivers/infiniband/hw/bnxt_re/roce_hsi.h`.
- The sibling generated header `sources/linux/include/linux/bnge/hsi.h` carries similar HWRM contracts for the BNGE driver, but its line numbers and some command coverage differ.
- Many fields contain host DMA addresses (`resp_addr`, `*_host_addr`, `host_src_addr`, `host_dest_addr`, `src_data_addr`, `dest_data_addr`, page table addresses). Correct DMA mapping, buffer length, and device access permissions are enforced by callers, not by this header.
- Command IDs, common response semantics, base include guard, and earlier HWRM structures are outside this chunk but are required for complete protocol use.

## Risks And Invariants

- ABI layout is the central invariant. Field order, width, padding arrays, struct size comments, and trailing `valid` bytes must match firmware exactly.
- Endianness is mixed intentionally. Control-plane HWRM fields are mostly little-endian, while packet/header fields in VXLAN, ntuple, decap, and flow matching structures include big-endian network-order fields.
- `enables` masks determine whether optional fields are meaningful. Setting payload fields without matching enable bits, or enabling fields with uninitialized payload data, can silently misconfigure firmware.
- `flags` fields often contain packed enums and bit masks. Consumers must apply the `_MASK` and `_SFT` constants rather than treating all flags as independent booleans.
- DMA-backed command buffers require size agreement. Query commands such as port, loopback, ECN, PCIe, generic, structured-data, NVM, WoL pattern, coredump, and RSS table/key operations expose host addresses and lengths that can cause truncation, stale data, or device DMA faults if mismatched.
- Firmware resource IDs are stateful. VNIC IDs, ring IDs, ring group IDs, filter IDs, flow handles, stat contexts, RSS contexts, tunnel destination port IDs, and NVM directory indices must be paired with the right allocate/free/query sequence in callers.
- Some response payloads are very large or array-based, such as `hwrm_cfa_flow_info_output`, `pcie_ctx_hw_stats_v2`, `hwrm_port_phy_fdrstat_output`, and self-test names. Copying or stack allocation decisions in consumers need to respect these sizes.
- This is generated-style hardware contract data. Manual edits risk diverging from firmware and from generated sibling headers.

## Unresolved Cross-Chunk References

- The range begins at line 5293 inside `struct rx_port_stats_ext`; its declaration and earlier fields are in the previous chunk.
- The header preamble, include guard opening, base command numbers, common HWRM definitions, and earlier port/stat structures are outside this chunk.
- `req_type` numeric values are not visible in these structs; callers must use definitions from earlier in the header or companion command setup helpers.
- The exact send path, locking, DMA mapping, and error propagation live in BNXT/BNGE/RDMA driver code, not in this header.
- Line 11301 closes the entire header, so there is no following source chunk for this file after `hcomm_status` and `HCOMM_STATUS_STRUCT_LOC`.
