# Chunk Research: chunk_dd613389ab68_0001

Source path: `sources/linux/drivers/net/ethernet/qlogic/qed/qed_hsi.h`  
Line range: 1-7575

## Scope

This chunk is the first 7,575 lines of `qed_hsi.h`, a hardware/software interface header for the QLogic/Marvell `qed` NIC driver. It defines wire-format and DMA-format structs, enum opcode spaces, packed bitfield masks, runtime-init offsets, and public initialization/configuration prototypes consumed by the driver and firmware command paths.

The chunk is declaration-heavy. It has no executable C function bodies, but it encodes control flow indirectly through ramrod command IDs, event opcodes, completion queue element opcodes, firmware context state fields, and helper API prototypes that are implemented elsewhere.

## APIs And Exported Contracts

- Header setup: guarded by `_QED_HSI_H`; includes Linux base types plus QED protocol HSI headers for common, storage, TCP, FCoE, Ethernet, iSCSI, NVMf/TCP, iWARP, RDMA, RoCE, and FCoE interface data. It forward-declares `struct qed_hwfn` and `struct qed_ptt` for register/runtime-init helper APIs.
- Common/core LL2 interface: defines common and core event/ramrod opcodes, LL2 error policy enums, LL2 RX/TX stats structs, RX producer updates, RX/TX BDs, RX CQE unions, queue start/stop/update ramrods, and core connection contexts across X/T/U/M/P/Y storms.
- Event ring interface: defines `union event_ring_data`, `struct event_ring_entry`, `struct event_ring_next_addr`, and `union event_ring_element`. The event payload depends on common, iSCSI, RDMA, VF-PF, cleanup, and firmware-error data.
- PF/VF slowpath control: defines PF start/update tunnel and DCB ramrods, VF start/stop ramrods, VF zone structs, personality and port-mode enums, tunnel classification modes, error/recovery scope enums, SPQE headers, and rate-limit update ramrods.
- DMAE/IGU/SDM/PXP/QM hardware descriptors: defines DMAE command layout and command-source/destination enums, DMAE parameter flags, IGU cleanup/command/mapping/MSI-X descriptors, parser encapsulation enable bits, QM bypass/opportunistic/PQ map structs, SDM aggregate interrupt command structs, and physical/virtual memory descriptors.
- Init-tool model: defines init requirement structs for BRB, ETS, NIG, QM port/PQ/RL/vport; init binary buffer headers; FW version/assert metadata; init mode/phase/split enums; init array headers; init operations and sources; IRO records; GTT BAR map constants; and a large generated table of runtime array offsets.
- Public helper prototypes in this chunk:
  - `qed_qm_pf_mem_size`
  - `qed_qm_common_rt_init`
  - `qed_qm_pf_rt_init`
  - `qed_init_pf_wfq`
  - `qed_init_pf_rl`
  - `qed_init_vport_wfq`
  - `qed_init_vport_tc_wfq`
  - `qed_init_global_rl`
  - `qed_send_qm_stop_cmd`
  - `qed_set_vxlan_dest_port`
  - `qed_set_vxlan_enable`
  - `qed_set_gre_enable`
  - `qed_set_geneve_dest_port`
  - `qed_set_geneve_enable`
  - `qed_set_vxlan_no_l2_enable`
  - `qed_gft_disable`
  - `qed_gft_config`
  - `qed_enable_context_validation`
  - `qed_get_protocol_type_str`
  - `qed_get_ramrod_cmd_id_str`
  - `qed_set_rdma_error_level`
  - `qed_fw_overlay_mem_alloc`
  - `qed_fw_overlay_init_ram`
  - `qed_fw_overlay_mem_free`
- Ethernet interface: defines Ethernet per-PF/per-queue stats, Ethernet storm connection contexts, Ethernet event and ramrod opcode spaces, filter command/header/type structs, RSS config, RX/TX vport modes, TPA params, RX/UDP/OpenFlow/GFT filter ramrods, RX/TX queue start/stop/update ramrods, vport start/stop/update ramrods, GFT CAM/profile/RAM structs, and E4/E5 Xstorm aggregate context variants.
- RDMA task and common RDMA interface: defines RDMA task contexts across Y/M/U/T storms, DIF-related task state, `rdma_task_context`, RDMA init/close/CNQ/CQ/MR/SRQ namespace ramrods, RDMA event and ramrod IDs, firmware return codes, TID type enum, SRQ/XRC contexts, and Ustorm RDMA connection aggregate context.
- TOE interface: defines TOE connection storm contexts, TOE init/offload/update ramrods, TOE RX/TX BDs and CQEs, TOE RSS/TSS/GRQ configuration, TOE ramrod IDs, RX and TX completion opcodes, TOE doorbell data, and TOE connection aggregate contexts.
- RoCE interface through the chunk boundary: defines RoCE X/T/U/M/P/Y storm contexts, `roce_conn_context`, CQE/error/event/DCQCN stats, create/modify/query/destroy QP ramrods, suspended-QP runtime/query layouts, UD QP ramrod, RoCE init/update function params, RoCE LL2 CQE payload, RoCE event and ramrod ID spaces, and begins `xstorm_roce_conn_ag_ctx_dq_ext_ld_part`.

## Control Flow Encoded By Data

- Ramrod command IDs model firmware slowpath operations. Common, core, Ethernet, TOE, RDMA, and RoCE each have separate command enums, and `struct ramrod_header`/`struct slow_path_element` provide the generic SPQE carrier with `cid`, `cmd_id`, `protocol_id`, `echo`, and DMA payload pointer.
- Event opcodes model asynchronous completions on the event ring. `struct event_ring_entry` carries `protocol_id`, `opcode`, `vf_id`, `echo`, `fw_return_code`, an async flag, and an 8-byte union payload. Callers must decode `data` according to the protocol/opcode pair.
- Queue lifecycle is represented by start/stop/update ramrods for LL2 core queues and Ethernet RX/TX queues. Queue start structs bind PBL addresses, CQE/BD rings, status block IDs/indexes, QM PQ IDs, MTU/vport IDs, completion flags, statistics IDs, TPH hints, PMD/notification flags, and producer/consumer addresses.
- PF/VF lifecycle control is represented by PF start/update, VF start/stop, initial cleanup, and VF zone structures. The PF start ramrod seeds event ring, consolidation queue, tunnel config, outer tag config, HSI version, personality, MF mode, and firmware error mode.
- Init-tool control is modeled as a small bytecode: `union init_op` discriminates reads, writes, raw ops, mode/phase conditionals, delays, and callbacks. Runtime offsets map symbolic register arrays into a generated runtime-init data buffer consumed by init logic implemented outside this header.
- QM control flow is exposed by helper prototypes and runtime structs: callers compute memory needs, initialize common engine runtime values, initialize PF runtime values, program PF/vport/global rate limit and WFQ, then optionally stop or release PQ ranges.
- Ethernet control flow includes filter add/remove/update, vport mode/RSS/TPA changes, GFT action/filter updates, and queue/vport start/stop/update operations. `eth_return_code` packs protocol return code and RX/TX origin in one byte.
- TOE control flow includes function init, offload initiation, terminate/query/update/reset/invalidate/searcher-delete ramrods, app buffer and page pointer rings, RX completion opcodes for TCP state/data events, TX completion opcodes, and doorbell updates.
- RDMA/RoCE control flow includes function init/close, CQ lifecycle, TID/MR registration and deregistration, SRQ create/modify/destroy, namespace tracking, QP create/modify/query/destroy/suspend/resume/flush operations, plus query/create suspended-QP runtime snapshots.

## State And Data Layout

- Endianness is explicit: hardware-visible fields generally use `__le16`, `__le32`, `struct regpair`, `dma_addr_t`, or fixed `u8` arrays. The layout is ABI-like: field order, size, padding, and reserved bits are significant for firmware compatibility.
- Bitfields are encoded as integer fields plus `*_MASK` and `*_SHIFT` macros. This pattern appears in nearly every aggregate context, BD, ramrod, mode/config struct, and completion/error struct. Callers are expected to use mask/shift helpers or equivalent operations rather than C bitfields.
- Storm contexts separate firmware state by processor/storm: Xstorm, Ystorm, Pstorm, Tstorm, Ustorm, and Mstorm. Aggregate contexts contain firmware condition flags (`CF*`), enable bits (`CF*EN`), rule enables, queue membership flags (`EXIST_IN_QM*`), flush/slow-path/terminate flags, producers/consumers, physical queue IDs, DPI values, and protocol-specific state such as EDPM, PSN, CQ producers, TCP sequence state, DIF state, and RoCE migration/flush state.
- Connection context structs compose per-storm state into one firmware context object:
  - `core_conn_context`
  - `eth_conn_context`
  - `toe_conn_context`
  - `roce_conn_context`
  - `rdma_task_context`
- Stats state uses `struct regpair` counters for 64-bit firmware-maintained quantities, including LL2, Ethernet tunnel/drop/TPA stats, RDMA sent/received stats, RoCE DCQCN and error/event counters, and per-port parser/drop stats.
- Runtime-init state is a generated symbolic index space. Offsets such as `CAU_REG_*_RT_OFFSET`, `PSWRQ2_REG_*_RT_OFFSET`, `QM_REG_*_RT_OFFSET`, `NIG_REG_*_RT_OFFSET`, and similar constants define positions in a runtime array rather than live variables in this header.
- DMA state is represented by host/firmware address pairs (`struct regpair`), PBL base addresses, page counts, buffer sizes, CQ/SQ/RQ/ORQ/IRQ PBLs, output-parameter DMA addresses, and `struct phys_mem_desc`/`struct virt_mem_desc` host allocation descriptors.

## Dependencies

- Linux infrastructure: `<linux/types.h>`, `<linux/io.h>`, `<linux/bitops.h>`, `<linux/delay.h>`, `<linux/kernel.h>`, `<linux/list.h>`, and `<linux/slab.h>` provide fixed-width types, endian types, `BIT()`, booleans, allocation and kernel helpers used by declarations/prototypes.
- QED shared HSI headers provide many referenced constants and structs: `struct regpair`, `parsing_and_err_flags`, `parsing_err_flags`, `igu_prod_cons_update`, `timers_context`, `tcp_init_params`, `tcp_offload_params`, `tcp_update_params`, `rdma_srq_id`, `tdif_task_context`, `rdif_task_context`, `union rdma_eqe_data`, iSCSI EQE/connect results, and protocol limits such as `NUM_OF_TCS`, `NUM_OF_GLOBAL_QUEUES`, `ETH_RSS_*`, `ETH_FILTER_RULES_COUNT`, `RDMA_MAX_IRQ_ELEMS_IN_PAGE`, and `MAX_NUM_PORTS`.
- The helper prototypes depend on implementation files outside this chunk, likely QED init/runtime and hardware access modules. They require valid `struct qed_hwfn`, `struct qed_ptt`, and register access semantics not defined in this header.
- Firmware compatibility is an external dependency. Many structs are firmware ABI contracts, not internal-only driver structs. Reserved fields and comments such as `$$KEEP_ENDIANNESS$$` imply generated HSI constraints that must match firmware images and init binaries.
- Runtime offset constants depend on generated init binaries and register definitions outside this file. Consumers must use matching firmware/init data; offset drift would silently program wrong runtime registers.

## Risks And Fragile Areas

- ABI/layout risk is high. Reordering fields, changing integer widths, converting explicit padding/reserved arrays, or replacing mask/shift fields with C bitfields can break firmware DMA interpretation.
- Endianness risk is high. Host-side code must populate `__le16`/`__le32` fields in little-endian form. Some structs are marked `$$KEEP_ENDIANNESS$$`, and raw byte arrays or MAC/GID arrays need careful byte-order handling.
- Bit mask duplication and generated names are error-prone. Several structs contain dense `flags0` through `flags14` fields with many similar `CF`, `CF_EN`, `RULE`, `FLUSH`, and `RESERVED` macros. A wrong mask or shift can manipulate a valid neighboring bit.
- Protocol/opcode spaces are separate but numerically overlapping. Code must use `protocol_id` with the correct per-protocol enum; interpreting a RoCE ramrod ID as Ethernet or common would be wrong despite similar carrier structs.
- Runtime offset arrays are fragile. Sizes such as CAU, PSWRQ2 ILT, QM, NIG, CDU, and PBF runtime ranges assume exact generated array layouts. Off-by-one use or firmware mismatch can corrupt unrelated initialization registers.
- Large DMA payload structs contain embedded arrays sized by external constants. Changes to `ETH_RSS_IND_TABLE_ENTRIES_NUM`, `NUM_OF_GLOBAL_QUEUES`, or `RDMA_MAX_IRQ_ELEMS_IN_PAGE` alter ABI payload size and must remain synchronized with firmware.
- Several comments contain typos or stale wording, for example "Retur" and "Enable or disable GRE tunnel" on a Geneve helper. The declarations are still meaningful, but generated comments should not be treated as authoritative when they conflict with field names.
- The chunk boundary cuts a struct mid-definition at line 7575. Any compile/layout conclusion for `struct xstorm_roce_conn_ag_ctx_dq_ext_ld_part` is incomplete without the next chunk.

## Unresolved Cross-Chunk References

- `struct xstorm_roce_conn_ag_ctx_dq_ext_ld_part` begins at line 7398 and is incomplete at line 7575. Its remaining flags and trailing fields continue in the next chunk; any context-size or field-completeness analysis must be deferred.
- Later lines of `qed_hsi.h` likely define additional RoCE, iWARP, FCoE, iSCSI, NVMf/TCP, and storage protocol contexts and ramrods that integrate with enums and common carrier structs in this chunk.
- The include guard closes after this chunk, so the header's full dependency and declaration set cannot be validated from this chunk alone.
- Implementations for the public helper prototypes are not in this chunk. Cross-reference needed to verify return semantics, locking expectations, register access ordering, and error handling in actual callers/definitions.
- External HSI headers define many referenced data types and constants; their exact layouts are not visible in this chunk and must be reconciled in their own reports.
