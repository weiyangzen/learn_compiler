## `sources/bpf-next/drivers/infiniband/hw/cxgb4/provider.c`
- Purpose: RDMA provider glue for Chelsio cxgb4 iWARP; owns `ib_device_ops` registration, user context lifecycle, PD allocation, mmap exposure, port/device query paths, sysfs attributes, and device register/unregister.
- Key symbols/configuration: module param `fastreg_support`; ucontext handlers `c4iw_alloc_ucontext()`/`c4iw_dealloc_ucontext()`; mmap dispatcher `c4iw_mmap()` with `CXGB4_MMAP_*`; stats/sysfs helpers; `c4iw_dev_ops`; `c4iw_register_device()`.
- Dependencies/integration: depends on RDMA core verbs/iw_cm APIs, Chelsio low-level device fields in `rdev.lldi`, mmap bookkeeping helpers from `iw_cxgb4.h`, and queue/stat limits from `t4.h`.
- Risks/study notes: ABI compatibility is explicit in the downlevel `libcxgb4` branch; `c4iw_alloc_ucontext()` toggles `T4_STATUS_PAGE_DISABLED` on the shared device when old userspace is detected; `c4iw_mmap()` is one-shot because it removes the saved mapping before remap; `query_gid` synthesizes GID from Ethernet MAC, so this file is firmly Ethernet/iWARP-facing rather than InfiniBand-native.

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/qp.c`
- Purpose: queue pair and shared receive queue implementation for cxgb4: queue allocation, firmware resource programming, WQE construction, send/recv posting, QP state machine, termination/flush handling, and SRQ create/destroy paths.
- Key symbols/configuration: module params `db_delay_usecs`, `ocqp_support`, `db_fc_threshold`, `db_coalescing_threshold`, `max_fr_immd`; resource helpers `alloc_ird()`/`free_ird()`; queue builders such as `create_qp()`, `build_rdma_send/write/read/memreg`, `post_write_cmpl()`; verbs entry points `c4iw_post_send()`, `c4iw_post_receive()`, `c4iw_create_qp()`, `c4iw_modify_qp()`, `c4iw_destroy_qp()`, SRQ functions.
- Dependencies/integration: tightly coupled to `t4.h` queue layout/doorbells, `t4fw_ri_api.h` firmware WR formats, resource allocators in `resource.c`, endpoint/EP disconnect logic, and RDMA core verbs objects exposed via `provider.c`.
- Risks/study notes: much of the logic depends on wrap-aware writes into ring buffers and exact `len16` sizing; user QPs require BAR2 mappings and fail if queue IDs are outside BAR2 range; the NVMe-oF-style write-completion fast path is feature- and shape-gated; state changes mix mutex, spinlock, waitqueue, CQ callbacks, and EP refcounting, so teardown/error transitions are the hardest path to reason about.

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/resource.c`
- Purpose: crude resource manager for cxgb4 identifiers and memory pools: QIDs, PDIDs, TPT entries, SRQ indices, and generic-allocator-backed PBL/RQT/on-chip queue memory.
- Key symbols/configuration: `c4iw_init_resource()`, `c4iw_get_resource()`/`c4iw_put_resource()`, `c4iw_get_cqid()`/`c4iw_get_qpid()`, pool create/alloc/free/destroy functions for `pbl`, `rqt`, and `ocqp`, plus SRQ index alloc/free.
- Dependencies/integration: uses `c4iw_id_table_*` APIs, `gen_pool`, and per-ucontext `cqids`/`qpids` lists so CQ/QP IDs sharing the same doorbell page can be recycled together; stats are updated through `rdev->stats`.
- Risks/study notes: `c4iw_get_cqid()`/`c4iw_get_qpid()` can exit early on intermediate `kmalloc` failure after consuming a base QID, leaving partially populated alias lists; `c4iw_destroy_resource()` frees TPT/QID/PDID tables but the visible snippet does not free `srq_table`; pool create functions accept partial coverage and warn instead of failing hard, so “success” may still mean reduced capacity.

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/restrack.c`
- Purpose: driver-specific `restrack` dump support for cxgb4 QPs, CQs, CM IDs, and MRs via RDMA netlink.
- Key symbols/configuration: snapshot helpers `fill_sq()`, `fill_rq()`, `fill_cq()`, `fill_cqe()`, plus exported fillers `c4iw_fill_res_qp_entry()`, `c4iw_fill_res_cm_id_entry()`, `c4iw_fill_res_cq_entry()`, `c4iw_fill_res_mr_entry()`.
- Dependencies/integration: depends on RDMA restrack/netlink helpers, cxgb4 queue/CQE definitions from `t4.h`, endpoint structs from `iw_cxgb4.h`, and hardware TPTE reads via `cxgb4_read_tpte()`.
- Risks/study notes: user QPs/CQs are intentionally skipped because driver-side queue state is unavailable; dumps are partial snapshots, not full queue walks; CM-ID dumping copies endpoint state under mutex into temporary storage to avoid use-after-unlock; MR dump silently returns `0` after logging if TPTE read fails, so missing MR detail can mean hardware-read failure rather than no resource.

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/t4.h`
- Purpose: core cxgb4 transport header defining queue/CQ/status-page layouts, sizing constants, CQE encoding, queue bookkeeping structs, and inline MMIO/ring helpers.
- Key symbols/configuration: `struct t4_status_page`, `union t4_wr`, `union t4_recv_wr`, `struct t4_sq/rq/wq/srq/cq`, constants like `T4_EQ_ENTRY_SIZE`, `T4_MAX_SEND_SGE`, `T4_MAX_FR_IMMD`, CQE decode macros, and doorbell helpers `t4_ring_sq_db()`/`t4_ring_rq_db()`/`t4_ring_srq_db()`.
- Dependencies/integration: includes Chelsio hardware/firmware headers and is the mechanical contract used by `qp.c`, CQ code, restrack dumping, and mmap/status-page handling.
- Risks/study notes: many helpers assume the queue has an extra trailing status-page slot at `queue[size]`; memory ordering around WQ/CQ updates is manual with `wmb()`/`rmb()`; several limits are derived from struct sizes and slot counts, so firmware-ABI drift would break them; `struct t4_dev_status_page` sits after the include guard, making repeated inclusion a visible redefinition hazard.

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/t4fw_ri_api.h`
- Purpose: firmware RDMA interface ABI for Chelsio T4/T5/T6: opcodes, flags, resource messages, queue work-request formats, TPTE layout, INIT/FINI/TERMINATE messages, and bitfield macros.
- Key symbols/configuration: enums `fw_ri_wr_opcode`, `fw_ri_wr_flags`, `fw_ri_res_type/op`; structs `fw_ri_res_wr`, `fw_ri_rdma_write_wr`, `fw_ri_send_wr`, `fw_ri_rdma_read_wr`, `fw_ri_fr_nsmr_wr`, `fw_ri_wr`, and all `FW_RI_*` bit macros.
- Dependencies/integration: consumed directly by `qp.c` and `t4.h`; all queue builders fill these wire structs with explicit endianness conversion before passing them to firmware.
- Risks/study notes: this is strict wire-format code, so field sizing, ordering, and `len16` math are ABI-critical; many permission/address fields are bit-packed rather than typed; flexible-array payload variants (`IMMD`, `ISGL`, `DSGL`) are central to queue wrap logic and easy places for sizing mistakes.

## `sources/bpf-next/drivers/infiniband/hw/efa/Kconfig`
- Purpose: build-time toggle for the Amazon EFA RDMA driver.
- Key symbols/configuration: `config INFINIBAND_EFA`; depends on `PCI_MSI`, `64BIT`, `!CPU_BIG_ENDIAN`, and `INFINIBAND_USER_ACCESS`; module name is `efa`.
- Dependencies/integration: gates compilation of the `drivers/infiniband/hw/efa` subtree and encodes platform assumptions directly in Kconfig.
- Risks/study notes: EFA is explicitly disabled on big-endian and non-64-bit builds here, which matches the MMIO/DMA-heavy ABI visible in the headers.

## `sources/bpf-next/drivers/infiniband/hw/efa/Makefile`
- Purpose: selects the EFA object list when `CONFIG_INFINIBAND_EFA` is enabled.
- Key symbols/configuration: `obj-$(CONFIG_INFINIBAND_EFA) += efa.o`; aggregate objects `efa_com_cmd.o efa_com.o efa_main.o efa_verbs.o`.
- Dependencies/integration: shows the communication layer (`efa_com*`) and verbs/device layer (`efa_main`, `efa_verbs`) are linked into one module.
- Risks/study notes: useful roadmap for reading order; the ABI/transport files in this prompt are only part of the whole driver.

## `sources/bpf-next/drivers/infiniband/hw/efa/efa.h`
- Purpose: top-level EFA driver interface/struct header for verbs-facing device, CQ/QP/MR/PD/AH/ucontext objects, IRQ bookkeeping, stats, and exported function prototypes.
- Key symbols/configuration: `struct efa_dev`, `efa_ucontext`, `efa_pd`, `efa_mr`, `efa_cq`, `efa_qp`, `efa_ah`, `efa_eq`, and atomic stats fields like `create_qp_err`, `mmap_err`, `keep_alive_rcvd`.
- Dependencies/integration: pulls in `rdma/efa-abi.h`, RDMA verbs, PCI, and `efa_com_cmd.h`; provides the object model that `efa_verbs.c` and `efa_main.c` will implement around the communication layer from `efa_com.c`.
- Risks/study notes: user mappings are first-class, with explicit `rdma_user_mmap_entry *` members on CQ/QP objects; CQ interrupt-enabled objects are indexed in `cqs_xa`; comments explicitly warn to use only `atomic64` for stats.

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_admin_cmds_defs.h`
- Purpose: EFA admin command ABI definitions for creating/destroying/querying/modifying QPs/CQs/EQs/AHs/MRs/PDs/UARs, fetching features/stats, and describing device capabilities.
- Key symbols/configuration: admin opcodes and feature IDs, queue/QP state enums, command/response structs like `efa_admin_create_qp_cmd`, `efa_admin_reg_mr_cmd`, `efa_admin_create_cq_cmd`, `efa_admin_get_feature_resp`, plus bit masks such as `EFA_ADMIN_CREATE_QP_CMD_*` and `EFA_ADMIN_FEATURE_DEVICE_ATTR_DESC_*`.
- Dependencies/integration: the wire contract used by `efa_com.c` and presumably `efa_com_cmd.c`; fields like doorbell offsets, LLQ descriptor offsets, page-size shifts, and feature capability bits drive userspace-visible verbs behavior.
- Risks/study notes: many fields are MBZ/reserved and must stay zero; several commands mix physical and virtual addressing modes, keyed by flags; capability evolution is visible in paired feature descriptors (`QUEUE_ATTR_1` and `_2`) and in the version macros at the top.

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_admin_defs.h`
- Purpose: base queue descriptor ABI for EFA admin submission/completion/asynchronous/event queues.
- Key symbols/configuration: status enum `efa_admin_aq_completion_status`; common descriptors `efa_admin_aq_common_desc`, `efa_admin_acq_common_desc`, `efa_admin_aenq_common_desc`; queue entries `efa_admin_aq_entry`, `efa_admin_acq_entry`, `efa_admin_aenq_entry`, `efa_admin_eqe`; phase/flag masks.
- Dependencies/integration: forms the low-level queue layout consumed by `efa_com.c` for polling, interrupt completion, AENQ handling, and EQ consumption.
- Risks/study notes: the phase-bit scheme is central, and `efa_com.c` uses memory barriers around it; completion status is coarse and converted later to errno values, so debugging often needs both status and extended status.

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_com.c`
- Purpose: EFA communication layer that initializes admin/AENQ/EQ rings, submits admin commands, matches completions to contexts, handles interrupts/polling, performs readless MMIO register reads, validates device/controller versions, and issues device reset/EQ admin commands.
- Key symbols/configuration: constants `ADMIN_CMD_TIMEOUT_US`, `EFA_ASYNC_QUEUE_DEPTH`, `EFA_ADMIN_QUEUE_DEPTH`, controller version triplet `EFA_CTRL_*`; private `efa_comp_ctx`; admin init helpers; `efa_com_cmd_exec()`; interrupt handlers; reset/version/DMA-width helpers; EQ init/destroy logic.
- Dependencies/integration: relies on `efa_admin_defs.h`/`efa_admin_cmds_defs.h` wire structs, `efa_regs_defs.h` bitfields and BAR offsets, coherent DMA queues, and RDMA logging helpers via `efa_dev`.
- Risks/study notes: command-ID routing assumes queue depth is power-of-two and embeds context ID in the low bits; timeouts clear `EFA_AQ_STATE_RUNNING_BIT`, effectively taking the admin queue offline; version validation visibly compares extracted controller fields against a separately encoded minimum, so that comparison path merits scrutiny; polling vs interrupt completion share the same completion parser, which is good for behavior parity.

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_com.h`
- Purpose: public interface for the EFA communication layer and the in-memory admin/AENQ/EQ state it manages.
- Key symbols/configuration: `struct efa_com_admin_queue`, `efa_com_admin_sq/cq`, `efa_com_aenq`, `efa_com_mmio_read`, `efa_com_dev`, `efa_com_eq`, handler typedefs, queue state bits `EFA_AQ_STATE_*`, and exported functions such as `efa_com_admin_init()`, `efa_com_cmd_exec()`, `efa_com_eq_init()`, `efa_com_dev_reset()`.
- Dependencies/integration: bridges hardware ABI headers (`efa_admin_*`, `efa_regs_defs.h`) to the driver’s higher-level code in `efa_main`/`efa_verbs`.
- Risks/study notes: the header intentionally exposes substantial mutable transport state, including raw `void *` device pointers and the opaque completion-context pool fields; queue state, semaphore throttling, and completion matching are tightly coupled to the implementation in `efa_com.c`, so external users must treat these structs as transport internals rather than generic helpers.
