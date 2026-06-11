## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_hw.c`
Purpose: core hardware-control implementation for the Emulex RoCE driver. It owns mailbox command submission/completion, queue allocation and teardown, EQ/CQ/MQ interrupt plumbing, QP/CQ/SRQ/PD/MR lifecycle commands, async event dispatch, DCBX service-level setup, and top-level HW init/cleanup.

Important symbols/configuration:
- Mailbox/error translation: `ocrdma_mbx_cmd`, `ocrdma_nonemb_mbx_cmd`, `ocrdma_get_mbx_errno`, `ocrdma_get_mbx_cqe_errno`.
- Queue/EQ/MQ helpers: `ocrdma_alloc_q`, `ocrdma_free_q`, `ocrdma_build_q_pages`, `ocrdma_ring_*_db`, `ocrdma_create_eqs`, `ocrdma_create_mq`.
- Interrupt path: `ocrdma_irq_handler` walks EQEs, dispatches CQ handlers, rearms EQs, and increments adaptive interrupt counters.
- Resource verbs backends: `ocrdma_mbx_create_cq/qp/srq`, `ocrdma_mbx_destroy_*`, `ocrdma_mbx_alloc_pd/lkey`, `ocrdma_reg_mr`.
- Device discovery/setup: `ocrdma_mbx_query_fw_config`, `ocrdma_mbx_query_dev`, `ocrdma_mbx_query_fw_ver`, `ocrdma_mbx_get_phy_info`, `ocrdma_mbx_get_ctrl_attribs`, `ocrdma_mbx_create_ah_tbl`.
- Flow-control/service-level logic: `ocrdma_mbx_get_dcbx_config`, `ocrdma_parse_dcbxcfg_rsp`, `ocrdma_init_service_level`.
- Adaptive interrupt moderation: `ocrdma_eqd_set_task`, `ocrdma_modify_eqd`.

Dependencies:
- Linux kernel DMA, IRQ, waitqueue, mutex, spinlock, workqueue, endian helpers.
- RDMA core types/events/APIs from `ib_verbs.h`, `ib_cache.h`, `ib_user_verbs.h`.
- Driver-local ABI/layout from `ocrdma.h`, `ocrdma_hw.h`, `ocrdma_verbs.h`, `ocrdma_ah.h`; mailbox constants and wire structs from `ocrdma_sli.h` via `ocrdma_hw.h`.
- NIC-side transport entrypoint `be_roce_mcc_cmd` for some common mailbox commands.

Integration role:
- This is the implementation behind most function declarations in `ocrdma_hw.h`, consumed by `ocrdma_main.c`, verbs code, and stats code.
- It bridges RDMA verbs semantics to firmware mailbox protocol and device doorbells.
- It also mediates async firmware events into RDMA core `ib_event`s and CQ callbacks.

Risks:
- Heavy reliance on exact firmware bitfields and queue sizing; any struct/macro mismatch is ABI-breaking.
- Error handling is uneven: some paths use `BUG()`, some ignore mailbox failures during cleanup, some resource alloc failures can leave partial state.
- Concurrency is subtle around `mqe_ctx`, CQ callbacks, flush lists, and QP state transitions.
- Queue geometry code (`ocrdma_build_q_conf`, CQ count encoding, IRD setup) is hardware-specific and easy to regress.
- `ocrdma_mbx_create_qp` allocates SQ/RQ/IRD DMA buffers across multiple branches; teardown correctness depends on hitting the right labels.

Study notes:
- Read in layers: mailbox transport first, then init path (`ocrdma_init_hw`), then interrupt/event path, then individual resource commands.
- Cross-check every command builder against the matching request/response struct in `ocrdma_sli.h`.
- Pay attention to Gen SKH-R vs older ASIC branches; SRQ, DPP, CQ semantics, and IRD behavior differ.

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_hw.h`
Purpose: public hardware-layer header exposing low-level helpers and the verbs-facing mailbox API implemented in `ocrdma_hw.c`.

Important symbols/configuration:
- Endianness conversion helpers: `ocrdma_cpu_to_le32`, `ocrdma_le32_to_cpu`, `ocrdma_copy_cpu_to_le32`, `ocrdma_copy_le32_to_cpu`. They are no-ops on little-endian and per-word converters on big-endian.
- Doorbell mapping helper: `ocrdma_get_db_addr`.
- Exported lifecycle/verbs entrypoints: `ocrdma_init_hw`, `ocrdma_cleanup_hw`, `ocrdma_mbx_*`, `ocrdma_reg_mr`, `ocrdma_qp_state_change`, `ocrdma_flush_qp`, stats/service-level helpers.

Dependencies:
- Includes `ocrdma_sli.h`, so all mailbox/wire-format definitions flow through here.
- Depends on `struct ocrdma_dev` and related types from other driver headers.

Integration role:
- Serves as the interface between hardware-control code and the rest of the driver, especially verbs, stats, and main registration paths.
- Encapsulates endian/wire-format handling conventions that other code must honor before touching mailbox payloads.

Risks:
- The endian helpers assume lengths are multiples of 4 bytes.
- Header/API drift is possible: declarations such as `ocrdma_free_pd_range` and `ocrdma_query_config` are declared here, but visible implementations in the prompt do not match those names exactly.
- Because `ocrdma_sli.h` is pulled in directly, this header exposes many firmware ABI details transitively.

Study notes:
- Treat this as the boundary contract for `ocrdma_hw.c`.
- The missing/mismatched declarations are worth checking elsewhere in the repo; they may indicate stale prototypes or split implementations.

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_main.c`
Purpose: module entrypoint and RDMA-device integration layer. It registers the OCRDMA driver with the underlying `be_roce` transport, sets up `ib_device_ops`, exposes sysfs attributes, allocates/free driver-global resources, and coordinates add/remove/shutdown flows.

Important symbols/configuration:
- `ocrdma_dev_ops` and `ocrdma_dev_srq_ops`: hook verbs entrypoints and object sizing into RDMA core.
- `ocrdma_register_device`: populates GUID, node description/type, port count, netdev association, DMA segment size, and registers the IB device.
- `ocrdma_add` / `ocrdma_remove`: top-level probe/remove equivalents for the `be_roce` side.
- Sysfs: `hw_rev` and `hca_type`.
- Event and link-state plumbing: `ocrdma_event_handler`, `ocrdma_update_link_state`, `ocrdma_dispatch_port_active/error`.
- Module lifecycle: `ocrdma_init_module`, `ocrdma_exit_module`.

Dependencies:
- RDMA core headers for verbs, MAD, addressing, port immutables.
- Network stack helpers like `addrconf_addr_eui48`.
- Driver-local subsystems: verbs, AH, HW, stats, BE transport ABI, userspace ABI header `rdma/ocrdma-abi.h`.

Integration role:
- This is the driver’s glue code between PCI/NIC-facing `be_roce` callbacks and the RDMA core registration model.
- It sequences initialization as: allocate device -> init hardware -> allocate software resources -> initialize service level -> register IB device -> query/update link -> install stats and EQD work.
- It also ensures removal tears down workqueues, unregisters from RDMA core, releases stats/resources, and shuts down hardware.

Risks:
- `ocrdma_alloc_resources` checks `dev->attr.max_qp` before allocating `qp_tbl`; correctness depends on hardware attributes already being queried in `ocrdma_init_hw`.
- Error unwinding is centralized but coarse; failures after partial registration or resource creation rely on cleanup helpers being idempotent.
- SRQ ops are conditionally enabled only for `OCRDMA_ASIC_GEN_SKH_R`; any mismatch with firmware capability reporting would surface as feature skew.
- Link-state initialization suppresses an initial port error event until `OCRDMA_FLAGS_LINK_STATUS_INIT` is set.

Study notes:
- Use this file to understand full-driver lifecycle and RDMA core exposure.
- Follow call chains from `ocrdma_dev_ops` into verbs/HW code when studying a specific verb.

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_sli.h`
Purpose: firmware/SLI protocol definition header. It encodes the binary contract between driver and hardware/firmware: opcodes, bitfields, queue geometry constants, mailbox request/response layouts, CQE/EQE formats, statistics payloads, DCBX config structures, and command-specific flags.

Important symbols/configuration:
- Firmware command namespaces: `OCRDMA_SUBSYS_ROCE`, `OCRDMA_SUBSYS_COMMON`, `OCRDMA_SUBSYS_DCBX`, plus opcode enums.
- Queue and doorbell constants: `OCRDMA_*_OFFSET`, `OCRDMA_EQ_LEN`, `OCRDMA_MQ_LEN`, `OCRDMA_MQ_CQ_LEN`, page-size constants, `PAGES_4K_SPANNED`.
- Core wire structs: `ocrdma_mbx_hdr`, `ocrdma_mbx_rsp`, `ocrdma_mqe`, `ocrdma_pa`, `ocrdma_mcqe`, `ocrdma_eqe`, `ocrdma_cqe`.
- Resource command structs: create/destroy/query/modify for EQ, CQ, QP, SRQ, PD, LKEY/MR, AH table.
- Runtime protocol structures: `ocrdma_qp_params`, address-vector structs, stats response structs, DCBX config structs.

Dependencies:
- Pure header-level dependency on kernel integer/macros and whatever defines `BIT`, endian types, and packing attributes via surrounding includes.
- Consumed directly by `ocrdma_hw.h`/`ocrdma_hw.c`, and indirectly by most of the driver.

Integration role:
- This is the central ABI/binary-tooling reference for the driver. Every mailbox builder/parser in `ocrdma_hw.c` depends on these layouts and masks matching firmware exactly.
- It also defines resource limits and sizing assumptions used throughout init and verbs paths.

Risks:
- Extremely sensitive to packing, field width, and endian semantics; any accidental struct change would corrupt firmware communication.
- Several names/values are typo-prone (`OCRDMA_MODIFY_SRQ__LIMIT_MASK`, `OCRDMA_PKEY_IDNEX_SHIFT`, `ADDVERTISED`, `NEG_FAILD`) and suggest this file should be edited very cautiously.
- Some macros imply hardware-generation specialization; misuse across ASIC families could corrupt queue setup.

Study notes:
- Best studied as a protocol reference alongside the command builders in `ocrdma_hw.c`.
- Separate concepts mentally: mailbox transport headers, queue/CQE/EQE formats, per-resource command payloads, then stats/DCBX payloads.

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_stats.c`
Purpose: statistics collection and debugfs exposure layer. It allocates DMA memory for firmware stats mailbox exchanges, periodically refreshes cached stats, exports formatted debugfs files, supports PMA counters for MAD handling, and exposes a reset-stats write interface.

Important symbols/configuration:
- Resource management: `ocrdma_alloc_stats_resources`, `ocrdma_release_stats_resources`.
- Formatting helpers: `ocrdma_add_stat` plus per-view renderers like `ocrdma_resource_stats`, `ocrdma_rx_stats`, `ocrdma_tx_stats`, `ocrdma_driver_dbg_stats`.
- Refresh path: `ocrdma_update_stats` throttles mailbox polling to roughly once per second.
- PMA integration: `ocrdma_pma_counters`.
- Debugfs operations: `ocrdma_dbgfs_ops_read`, `ocrdma_dbgfs_ops_write`, `ocrdma_add_port_stats`, `ocrdma_rem_port_stats`, global root setup/removal.

Dependencies:
- Uses firmware stats command backend `ocrdma_mbx_rdma_stats` and stats wire structs from `ocrdma_hw.h`/`ocrdma_sli.h`.
- Uses RDMA MAD/PMA definitions, debugfs, DMA allocation, mutexes, and helper macros like `convert_to_64bit` from headers not shown here.

Integration role:
- Hooks into device add/remove in `ocrdma_main.c`.
- Reuses the hardware mailbox path but keeps its own DMA buffer and mutex to serialize debugfs/PMA readers.
- Supplements firmware stats with software-side PD resource manager counters and async/CQE driver counters.

Risks:
- `ocrdma_alloc_stats_resources` leaks the DMA buffer if debugfs buffer allocation fails afterward; visible code returns `false` without freeing `mem->va`.
- Debugfs read path rejects partial reads and requires user buffer large enough for the whole formatted payload.
- The cached buffer size is fixed at `OCRDMA_MAX_DBGFS_MEM`; large debug views depend on careful truncation avoidance.
- `ocrdma_update_stats` assumes `dev->pd_mgr` exists when augmenting PD counters.

Study notes:
- This file is mostly presentation and polling logic; the true stats schema lives in `ocrdma_sli.h`.
- `ocrdma_driver_dbg_stats` is useful for mapping async/CQE error counters back to runtime error paths in `ocrdma_hw.c`.

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_stats.h`
Purpose: small public header for the stats/debugfs subsystem.

Important symbols/configuration:
- `OCRDMA_MAX_DBGFS_MEM` fixed buffer size for formatted debugfs output.
- `enum OCRDMA_STATS_TYPE` identifies each debugfs/stat view and the reset command channel.
- Exported functions cover debugfs lifecycle, stats resource allocation, per-device stats registration, and PMA counter fill.

Dependencies:
- Includes `linux/debugfs.h`, `ocrdma.h`, and `ocrdma_hw.h`, so it depends on both generic device definitions and hardware-mailbox types.

Integration role:
- Shared interface between `ocrdma_stats.c` and the main driver/module path.
- Provides the type tags stored in `struct ocrdma_stats` instances used as `file->private_data`.

Risks:
- Minimal logic here, but the fixed 4 KiB output assumption constrains every formatter in `ocrdma_stats.c`.
- Any change to `enum OCRDMA_STATS_TYPE` ordering must stay aligned with switch statements in the implementation.

Study notes:
- Read this header only as an API map; all substantive behavior is in `ocrdma_stats.c`.
