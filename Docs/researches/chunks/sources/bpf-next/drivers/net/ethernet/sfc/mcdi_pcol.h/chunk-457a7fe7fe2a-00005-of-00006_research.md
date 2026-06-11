## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`

**Purpose:** This chunk is an ABI/protocol definition header for Solarflare/Xilinx `sfc` MCDI firmware commands. It defines command IDs, privilege categories, request/response lengths, field byte offsets, field sizes, bit positions, enum values, and variable-length array sizing macros used to pack and parse management-controller messages.

**Important symbols/configuration:**
- Push I/O and virtualization: `MC_CMD_LINK_PIOBUF`, `MC_CMD_UNLINK_PIOBUF`, `MC_CMD_VSWITCH_*`, `MC_CMD_VPORT_*`, `MC_CMD_VADAPTOR_*`, `MC_CMD_EVB_PORT_ASSIGN`.
- RSS configuration: `MC_CMD_RSS_CONTEXT_ALLOC/FREE`, key/table get/set, and flags get/set. V2 allocation adds configurable indirection-table size.
- Diagnostics/debug: `MC_CMD_DUMP_DO`, `MC_CMD_DUMP_CONFIGURE_UNSOLICITED`, `MC_CMD_GET_WORKAROUNDS`, `MC_CMD_CHECK_SCHEDULER_CREDITS`, `MC_CMD_KR_TUNE`.
- Privilege/security controls: command-specific `MC_CMD_0x*_PRIVILEGE_CTG` mappings, `MC_CMD_PRIVILEGE_MASK`, `MC_CMD_LINK_STATE_MODE`.
- Device/client model: `CLIENT_HANDLE`, `PCIE_FUNCTION`, `MC_CMD_CLIENT_*`, `MC_CMD_GET_CLIENT_HANDLE`, `MC_CMD_SET_VI_USER`, client MAC address commands.
- Virtio support: feature discovery/test, queue init/fini, and doorbell offset queries via `MC_CMD_VIRTIO_*`.
- MAE support: field mask/value structures, mport/link endpoint selectors, capability queries, counter allocation/free/streaming, encapsulation-header allocation/update/free, MAC-address allocation/free, and action-set allocation.
- Variable-length ABI helpers use patterns like `*_LEN(num)`, `*_NUM(len)`, `*_MINNUM`, `*_MAXNUM`, and `*_MAXNUM_MCDI2`.

**Dependencies:** Visible definitions depend on protocol-wide categories and enums defined elsewhere, including `SRIOV_CTG_*`, `PCIE_INTERFACE`, `MAE_COUNTER_TYPE`, `MAE_COUNTER_ID`, `MAE_MPORT_END`, `RSS_MODE`, `DESC_ADDR_REGION`, and MCDI error/capability definitions such as `MC_CMD_ERR_ENOSPC`, `MC_CMD_ERR_EINVAL`, `MC_CMD_GET_CAPABILITIES*`.

**Integration role:** This is not executable logic; it is a generated-style wire-format contract between host driver code and NIC firmware. Driver code should use these macros to allocate message buffers, populate fields at exact offsets, test response lengths, decode bitfields, and gate commands by advertised firmware capability and privilege category.

**Risks:**
- ABI correctness is fragile: changing offsets, lengths, enum values, or bit positions would break firmware communication.
- Several commands have V1/V2/V3 layouts; callers must select layouts based on firmware support and response length.
- Variable-length commands must validate count/length formulas carefully, especially MCDI vs MCDI2 maximums.
- Endianness matters: many MAE packet fields are explicitly `*_BE`, MACs are network order, while most scalar control fields are byte-offset protocol integers.
- Reserved fields often must be zero; nonzero reserved bits may cause firmware rejection.
- Some commands can reset functions, tear down queues, enter offline BIST, or perform insecure/debug operations, so privilege checks and capability checks are operationally important.

**Study notes:**
- Treat this file as the authoritative binary schema for MCDI messages in this driver subset.
- Prefer existing accessor/packing helpers elsewhere in the driver over manual pointer arithmetic when using these macros.
- The chunk begins and ends mid-file; the final visible line is an incomplete `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN_DO_SET_SRC_MPORT_LBN` definition, so later V2 action-set fields are unavailable here.
- The MAE structures are especially important for hardware offload: they encode match keys, masks, encapsulation fields, counters, action sets, and m-port selection in fixed byte layouts.
