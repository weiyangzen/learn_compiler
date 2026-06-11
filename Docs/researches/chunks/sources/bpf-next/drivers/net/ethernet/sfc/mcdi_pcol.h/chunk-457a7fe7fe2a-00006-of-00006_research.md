## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`

Partial header view defining MCDI protocol constants for Solarflare/Xilinx `sfc` firmware commands. This chunk is ABI-facing: it describes exact command IDs, request/response lengths, field offsets, field widths, enum values, and array sizing macros consumed by driver code that packs and unpacks management-controller messages.

Important areas visible:

- MAE action-set allocation variants:
  - `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN_*`
  - `MC_CMD_MAE_ACTION_SET_ALLOC_V3_IN_*`
  - V3 extends V2 with `RDP_OVERWRITE` and `NET_CHAN`.
  - Fields cover VLAN push/pop, encapsulation, delivery m-port, counter list/counter ID, MAC replacement IDs, source m-port reporting, DSCP/ECN modification, RDP route overwrite, and network channel override.
- Action-set lifecycle:
  - `MC_CMD_MAE_ACTION_SET_FREE`
  - `MC_CMD_MAE_ACTION_SET_LIST_ALLOC`
  - `MC_CMD_MAE_ACTION_SET_LIST_FREE`
  - Supports batching up to 32 frees, and action-set lists with up to 62 IDs for MCDI1 or 254 for MCDI2.
- MAE outer/action rules:
  - `MC_CMD_MAE_OUTER_RULE_INSERT/REMOVE`
  - `MC_CMD_MAE_ACTION_RULE_INSERT/UPDATE/DELETE`
  - `MAE_ACTION_RULE_RESPONSE` encodes either `ASL_ID` or `AS_ID`, lookup-control bits, CT/recirc options, and counter ID.
- M-port management:
  - `MC_CMD_MAE_MPORT_LOOKUP`
  - `MC_CMD_MAE_MPORT_ALLOC`
  - `MC_CMD_MAE_MPORT_FREE`
  - `MAE_MPORT_DESC`
  - `MC_CMD_MAE_MPORT_READ_JOURNAL`
  - Defines alias/VNIC/net-port types, UUID fields, caller capability flags, zombie state, function/VF metadata, and clear-on-read journal format.
- Generic table API:
  - `TABLE_FIELD_DESCR`
  - `MC_CMD_TABLE_LIST`
  - `MC_CMD_TABLE_DESCRIPTOR`
  - `MC_CMD_TABLE_INSERT`
  - `MC_CMD_TABLE_DELETE`
  - Describes dynamic table discovery, key/response field descriptors, table types such as direct/BCAM/TCAM/STCAM, mask behavior, priority, mask IDs, and packed 32-bit data layout.
- Low-latency queue support:
  - `MC_CMD_QUEUE_HANDLE`
  - `MC_CMD_ALLOC_LL_QUEUES`
  - `MC_CMD_FREE_LL_QUEUES`
  - Queue handles combine a 24-bit queue number with an 8-bit queue type.

Dependencies and integration role:

- The constants depend on shared MCDI concepts defined elsewhere in the same protocol header or related headers, including `SRIOV_CTG_MAE`, `SRIOV_CTG_GENERAL`, `MAE_COUNTER_ID`, `MAE_MCDI_ENCAP_TYPE`, `MAE_CT_VNI_MODE`, `TABLE_ID`, and null ID values referenced in comments.
- Driver code using this header must use these offsets and lengths exactly when constructing firmware command buffers.
- The visible commands are management-plane ABI definitions, not executable logic. Correctness depends on callers obeying reserved-field, capability, mutually-exclusive-field, and length constraints documented in comments.

Risks and sharp edges:

- Many fields overlap by design, such as `MASK_WIDTH`/`MASK_ID` and `RESP_WIDTH`/`PRIORITY`; callers must select interpretation based on table type and descriptor flags.
- Reserved fields often must be zero, or sometimes zero/`0xffffffff`; failing that can cause firmware rejection or undefined behavior.
- `COUNTER_LIST_ID` and `COUNTER_ID` are explicitly mutually exclusive for action-set allocation.
- `AS_ID` and `ASL_ID` are distinguishable by MSB convention, but both use `0xffffffff` as a null value in their own contexts.
- Variable-length macros encode ABI limits separately for MCDI1 and MCDI2; using the wrong max can overflow command buffers or truncate requests.
- Journal entries may grow: readers must honor `SIZEOF_MPORT_DESC` stride instead of assuming `MAE_MPORT_DESC_LEN`.

Study notes:

- Treat this file as firmware ABI, not normal internal C API. Field names ending in `_OFST`, `_LEN`, `_LBN`, and `_WIDTH` are packing contracts.
- The MAE model visible here is: allocate action sets, optionally group them into action-set lists, insert match/action rules that reference those IDs, and manage supporting objects such as counters, m-ports, outer rules, and tables.
- For table programming, first discover tables with `MC_CMD_TABLE_LIST`, inspect layout with `MC_CMD_TABLE_DESCRIPTOR`, then pack key/mask/response words according to `TABLE_FIELD_DESCR`.
- For low-latency queues, queue type lives in the high 8 bits of the handle and must be masked off before BAR indexing, per the comment.
