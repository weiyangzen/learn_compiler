## `sources/bpf-next/drivers/infiniband/hw/mlx5/umr.h`
- Purpose: declarations and inline capability checks for mlx5 UMR (Unified Memory Region) operations used to register, revoke, and update memory-region translation/access state.
- Important symbols: `MLX5_MAX_UMR_SHIFT`, `MLX5_MAX_UMR_PAGES`, `MLX5_IB_UMR_XLT_ALIGNMENT`, `mlx5r_umr_get_xlt_octo()`, `mlx5r_umr_can_load_pas()`, `mlx5r_umr_can_reconfig()`, `struct mlx5r_umr_context`, `struct mlx5r_umr_wqe`.
- Dependencies: `mlx5_ib.h`, `MLX5_CAP_GEN()` capability bits, RDMA access flags such as `IB_ACCESS_REMOTE_ATOMIC` and `IB_ACCESS_RELAXED_ORDERING`.
- Integration role: gates higher-level WR construction in `wr.c`; exported prototypes cover MR revoke/reregistration, PAS/XLT updates, page-shift changes, and dma-buf page-size updates.
- Risks: capability predicates encode hardware quirks rather than simple feature presence; `length` cutoff depends on `PAGE_SIZE`; old hardware cannot update some MKC fields safely through UMR.
- Study notes: `mlx5r_umr_can_load_pas()` explicitly disables PAS-list use when `umr_modify_entity_size_disabled` is set because mkey-mask validation would always reject translation enablement.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/wr.c`
- Purpose: main send/receive work-request marshalling for mlx5 IB QPs, including standard send/RDMA WRs, UMR-based MR registration/invalidation, integrity/signature WQEs, and doorbell ringing.
- Important symbols: `mlx5_ib_opcode[]` maps IB opcodes to HW opcodes; `mlx5_ib_post_send()` and `mlx5_ib_post_recv()` are the core entry points; helpers build control/address/data/datagram/ETH/UMR/BSF/PSV segments.
- Dependencies: Linux mlx5 WQE layout types, `wr.h` edge-handling helpers, `umr.h` capability gating, RDMA verbs structs (`ib_send_wr`, `ib_reg_wr`, `ib_sig_attrs`), and various mlx5 HW constants.
- Integration role: sits between RDMA core verbs and SQ/RQ ring buffers; translates abstract WRs into device-specific WQEs, updates SQ bookkeeping, and issues MMIO doorbells via `mlx5r_ring_db()`.
- Risks: many paths depend on exact segment sizing/alignment and edge transitions; integrity registration chains multiple WQEs and fence state; several unsupported or invalid combinations return errors late during posting.
- Study notes: `set_reg_wr()` decides inline-vs-data-seg UMR payload based on `MLX5_IB_SQ_UMR_INLINE_THRESHOLD`; `handle_reg_mr_integrity()` may emit multiple WQEs for one IB WR; `qp->next_fence` carries ordering requirements across posts.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/wr.h`
- Purpose: inline helpers and prototypes for mlx5 send/recv WQE construction, especially wraparound-aware SQ copying.
- Important symbols: `MLX5_IB_SQ_UMR_INLINE_THRESHOLD`, `get_sq_edge()`, `handle_post_send_edge()`, `mlx5r_memcpy_send_wqe()`, plus prototypes for begin/finish/ring/post functions.
- Dependencies: `mlx5_ib.h` and fragment-buffer helpers such as `mlx5_frag_buf_get_wqe()` / `mlx5_frag_buf_get_idx_last_contig_stride()`.
- Integration role: shared low-level mechanics used by `wr.c` to copy variable-size WQE payloads while respecting fragment boundaries and 16-byte alignment.
- Risks: correctness depends on `seg` always being 16B aligned and `wqe_sz` being tracked in 16B units; off-by-one mistakes at SQ edges would corrupt subsequent WQEs.
- Study notes: `mlx5r_memcpy_send_wqe()` aligns only the final copied chunk to 16 bytes, preserving packed intermediate copies until the last fragment.

## `sources/bpf-next/drivers/infiniband/hw/mthca/Kconfig`
- Purpose: Kconfig definitions for the legacy Mellanox `mthca` low-level InfiniBand driver and its optional debug build.
- Important symbols/configuration: `CONFIG_INFINIBAND_MTHCA` is a PCI-dependent tristate; `CONFIG_INFINIBAND_MTHCA_DEBUG` enables compiled-in verbose debugging and defaults to `y` under `EXPERT`.
- Dependencies: PCI subsystem and the general kernel RDMA build environment.
- Integration role: controls whether `ib_mthca.o` is built and whether runtime `debug_level` support exists.
- Risks: debug support increases code size and enables noisy trace paths if module parameters are turned on.
- Study notes: the help text explicitly names supported hardware families Tavor (`MT23108`) and Arbel (`MT25208`).

## `sources/bpf-next/drivers/infiniband/hw/mthca/Makefile`
- Purpose: build recipe for the `ib_mthca` module.
- Important symbols/configuration: `obj-$(CONFIG_INFINIBAND_MTHCA) += ib_mthca.o`; object list enumerates core subsystems such as command handling, EQ/CQ/QP/MR/PD/SRQ, provider glue, UARs, and catastrophic error handling.
- Dependencies: the file set named in `ib_mthca-y`.
- Integration role: reveals the driver’s decomposition and link order at build time.
- Risks: none in logic; useful as a subsystem inventory for navigation.
- Study notes: `mthca_memfree.o` and `mthca_reset.o` indicate explicit support for both classic and MemFree-era device modes plus restart handling.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_allocator.c`
- Purpose: generic allocation utilities for mthca resource IDs, sparse pointer arrays, and DMA-backed queue buffers registered as MRs.
- Important symbols: `mthca_alloc()` / `mthca_free()` bitmap allocator, `mthca_array_*()` lazy page-backed pointer array, `mthca_buf_alloc()` / `mthca_buf_free()` for direct vs paged coherent buffers plus MR registration.
- Dependencies: `mthca_dev.h`, kernel bitmap/slab/DMA APIs, and `mthca_mr_alloc_phys()` / `mthca_free_mr()`.
- Integration role: foundational infrastructure used by CQ/QP/EQ/AV and other tables to manage IDs and hardware-visible buffers.
- Risks: `mthca_alloc_init()` requires `num` to be a power of two; `mthca_array_clear()` logs negative refcounts after the fact; buffer allocation has multi-step unwind paths across DMA pages and MR creation.
- Study notes: the ID allocator mixes a bitmap index with `alloc->top` to vary the returned high bits, presumably spreading object numbers instead of strictly reusing low IDs.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_av.c`
- Purpose: address-handle creation, destruction, serialization, and static-rate conversion for mthca UD traffic.
- Important symbols: `struct mthca_av`, `mthca_rate_to_ib()`, `mthca_get_rate()`, `mthca_create_ah()`, `mthca_destroy_ah()`, `mthca_read_ah()`, `mthca_ah_query()`, AV table init/cleanup.
- Dependencies: RDMA AH helpers (`rdma_ah_*`), `mthca_alloc`, DMA pool APIs, optional on-HCA DDR AV storage via BAR4 mapping.
- Integration role: translates RDMA AH attributes into the hardware AV format and chooses where AV storage lives: kmalloc, PCI DMA pool, or on-HCA memory.
- Risks: behavior differs sharply between MemFree and non-MemFree devices; `MTHCA_AH_ON_HCA` AHs cannot be fully queried/read back; old firmware rate semantics are special-cased.
- Study notes: non-GRH AVs still force `dgid[3] = 2` as an Arbel workaround; AV allocation falls back progressively from on-HCA storage to host memory.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_catas.c`
- Purpose: catastrophic error polling and optional device reset orchestration.
- Important symbols: periodic poll interval `MTHCA_CATAS_POLL_INTERVAL`, global `catas_list`, ordered workqueue `catas_wq`, module parameter `catas_reset_disable`, `handle_catas()`, `catas_reset()`.
- Dependencies: timers, workqueues, PCI restart path `__mthca_restart_one()`, global `mthca_device_mutex`, RDMA event dispatch.
- Integration role: maps a firmware-provided catastrophic error buffer, polls it, emits `IB_EVENT_DEVICE_FATAL`, logs decoded error type, and optionally schedules restart.
- Risks: `mthca_stop_catas_poll()` unconditionally `list_del()`s the device entry after init set only `INIT_LIST_HEAD`; safe only if lifecycle ensures the list head is valid and not already removed. Reset work invalidates `dev` after restart call.
- Study notes: error-type decoding uses the top byte of the first catastrophic register after `swab32(readl(...))`, matching device endianness conventions used elsewhere.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_cmd.c`
- Purpose: firmware command transport layer for mthca, supporting polling or event-driven completion, mailbox management, and many concrete FW commands.
- Important symbols: HCR register offsets, full opcode enum (`CMD_*`), time-class constants, `struct mthca_cmd_context`, `mthca_cmd_post_*()`, `mthca_cmd_poll()`, `mthca_cmd_wait()`, mailbox alloc/free, and all command wrappers like `mthca_QUERY_FW()`, `mthca_INIT_HCA()`, `mthca_MODIFY_QP()`, `mthca_MAD_IFC()`.
- Dependencies: `mthca_dev.h`, `mthca_config_reg.h`, `mthca_cmd.h`, `mthca_memfree.h`, MMIO accessors, DMA pool mailboxes, command EQ events via `mthca_cmd_event()`.
- Integration role: central ABI boundary to device firmware; every major subsystem uses it to discover capabilities, map ICM, transition objects, and issue management operations.
- Risks: correctness depends on exact mailbox field offsets and endianness macros; polling/event mode transition uses semaphores and token freelists; timeouts return `-EBUSY`, so late completions must be tolerated.
- Study notes: `mthca_cmd_post_dbell()` is an alternate fast path if firmware advertises command doorbells and the module parameter `fw_cmd_doorbell` is enabled; `mthca_QUERY_DEV_LIM()` is the main decoder for hardware limits and capability flags.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_cmd.h`
- Purpose: public command-layer interface and the shared structs/enums that describe firmware status codes, device limits, adapter identity, and HCA/IB init parameters.
- Important symbols: `MTHCA_MAILBOX_SIZE`, `MTHCA_CMD_STAT_*`, `DEV_LIM_FLAG_*`, `struct mthca_mailbox`, `struct mthca_dev_lim`, `struct mthca_adapter`, `struct mthca_init_hca_param`, `struct mthca_init_ib_param`, `struct mthca_set_ib_param`.
- Dependencies: RDMA verbs types and opaque `mthca_icm`/device structs from other headers.
- Integration role: shared contract between initialization/resource-management code and the implementation in `mthca_cmd.c`.
- Risks: many fields directly mirror firmware encodings and are consumed by offset-based unpackers; size/meaning differences between Tavor and Arbel are represented in unions and comments rather than type separation.
- Study notes: `struct mthca_dev_lim` already normalizes many raw firmware values into counts/sizes the rest of the driver can use without re-decoding the mailbox layout.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_config_reg.h`
- Purpose: fixed MMIO register offsets/sizes for command, event-clear, interrupt-clear, and EQ CI programming.
- Important symbols: `MTHCA_HCR_BASE`, `MTHCA_ECR_BASE`, `MTHCA_CLR_INT_BASE`, `MTHCA_EQ_SET_CI_SIZE`.
- Dependencies: included by command and EQ code for register mapping.
- Integration role: isolates hardware register layout constants from logic.
- Risks: none in this file; all consumers assume these offsets match BAR0 layout for supported HCAs.
- Study notes: Arbel/MemFree paths still mask firmware-provided addresses into BAR windows; these constants remain relevant mainly for Tavor/classic register mapping.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_cq.c`
- Purpose: completion queue creation, destruction, polling, resize support, event dispatch, and CQ doorbell programming.
- Important symbols: packed `struct mthca_cq_context`, CQE/error-CQE layouts, status/syndrome enums, `mthca_poll_cq()`, `mthca_cq_clean()`, `mthca_init_cq()`, `mthca_free_cq()`, `mthca_tavor_arm_cq()`, `mthca_arbel_arm_cq()`.
- Dependencies: `mthca_cmd.h`, `mthca_memfree.h`, allocator/buffer helpers from `mthca_dev.h`, QP/SRQ tables for WR-ID lookup and WQE reclamation.
- Integration role: bridges device CQE format to RDMA core `ib_wc`, manages hardware CQ context objects, and coordinates CQ ownership bits and consumer indices.
- Risks: polling logic depends on owner bits and memory barriers; error CQE handling on non-MemFree devices may rewrite CQEs instead of freeing them immediately; resize flow swaps buffers only after old CQ empties.
- Study notes: `mthca_poll_one()` caches the current QP pointer across CQEs to reduce table lookups; send vs recv decoding differs for normal vs error CQEs; Tavor and Arbel use different CI update/arming mechanisms.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_dev.h`
- Purpose: central internal header defining device-wide state, subsystem tables, shared constants, logging helpers, and cross-module prototypes.
- Important symbols: driver identity/version macros, HCA flags (`MTHCA_FLAG_*`), opcode enums, `struct mthca_dev`, resource-table structs (`mthca_cmd`, `mthca_limits`, `mthca_*_table`), `MTHCA_GET`/`MTHCA_PUT` endianness helpers, and the full internal API surface.
- Dependencies: provider/doorbell headers plus broad kernel PCI/DMA/timer/synchronization facilities.
- Integration role: the internal backbone tying every source file together; almost every module includes this header.
- Risks: large shared struct encourages tight coupling; many subsystems store raw MMIO mappings and capability flags in one object, so init/teardown ordering matters.
- Study notes: `MTHCA_GET` and `MTHCA_PUT` are heavily relied on by mailbox decoders/builders and enforce size-based endianness conversion at compile time.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_doorbell.h`
- Purpose: architecture-sensitive helpers for 64-bit doorbell MMIO writes and host-memory doorbell-record updates.
- Important symbols: doorbell offsets (`MTHCA_*_DOORBELL`), `MTHCA_DECLARE_DOORBELL_LOCK`, `mthca_write64_raw()`, `mthca_write64()`, `mthca_write_db_rec()`.
- Dependencies: `BITS_PER_LONG`, endianness helpers, optional spinlock use on 32-bit systems.
- Integration role: abstracts the hardware requirement for atomic 64-bit doorbell programming used by CQ/EQ/QP paths.
- Risks: 64-bit path assumes atomic `writeq` semantics; 32-bit path relies on a lock to serialize split writes; ordering is subtle and intentionally differs between MMIO and DB-record writes.
- Study notes: host-memory DB record writes on 32-bit issue `wmb()` between halves, while 64-bit simply stores the whole `u64`.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_eq.c`
- Purpose: event queue allocation, interrupt handling, event demultiplexing, EQ register mapping, and EQ ICM setup.
- Important symbols: EQ context/EQE layouts, event type enums and masks, `mthca_eq_int()`, Tavor vs Arbel interrupt handlers, `mthca_create_eq()`, `mthca_free_eq()`, `mthca_init_eq_table()`, `mthca_map_eq_icm()`.
- Dependencies: `mthca_cmd.h`, `mthca_config_reg.h`, CQ/QP/SRQ/CMD event callbacks, coherent DMA pages, request_irq/MSI-X APIs.
- Integration role: receives hardware async/completion/command notifications and routes them to CQ callbacks, QP/SRQ events, or firmware-command completions.
- Risks: owner-bit protocol and CI updates are synchronization-critical; EQ creation allocates DMA pages and a backing MR before SW2HW; interrupt setup differs substantially between Tavor, Arbel, shared INTx, and MSI-X.
- Study notes: `MTHCA_NUM_SPARE_EQE` is reserved so the driver can acknowledge progress before the HCA declares overflow; Arbel uses direct register writes for arm/set-CI while Tavor uses generic doorbells.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_mad.c`
- Purpose: management datagram processing, SM MAD snooping, trap forwarding, and MAD agent lifecycle.
- Important symbols: `mthca_process_mad()`, `smp_snoop()`, `node_desc_override()`, `forward_trap()`, `mthca_create_agents()`, `mthca_free_agents()`, `mthca_update_rate()`.
- Dependencies: RDMA MAD/SMI APIs, `mthca_MAD_IFC()` command wrapper, AH creation/destruction, port query.
- Integration role: firmware-backed MAD path for SMA/PMA/vendor MADs, plus driver-side bookkeeping to synthesize RDMA core events and maintain SM address handles.
- Risks: accepted MAD classes/methods are tightly filtered; trap forwarding assumes mlx hardware does not retain AH after post; SM AH swapping is lock-protected but lifetime-sensitive.
- Study notes: after successful PortInfo `SET`, the driver may emit `IB_EVENT_CLIENT_REREGISTER` and `IB_EVENT_LID_CHANGE`; node description in GET_RESP is overridden from `ib_device.node_desc`.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_main.c`
- Purpose: top-level PCI probe/remove, HCA init/close for Tavor and Arbel/MemFree variants, module parameters, profile validation, and global driver registration.
- Important symbols/configuration: module params `msi_x`, `tune_pci`, `debug_level`, profile knobs like `num_qp`, `num_cq`, `num_mtt`, `log_mtts_per_seg`; init paths `mthca_init_tavor()`, `mthca_init_arbel()`, `mthca_setup_hca()`, `__mthca_init_one()`, restart path `__mthca_restart_one()`.
- Dependencies: nearly every subsystem header, firmware command layer, PCI/MSI APIs, profile builder, memfree ICM helpers, and global `mthca_device_mutex`.
- Integration role: orchestrates complete device lifecycle from PCI enable/reset through FW boot, capability discovery, table setup, IRQ mode selection, RDMA registration, agent creation, and teardown.
- Risks: long error-unwind chains depend on strict ordering; MSI-X fallback retries full setup; initialization differs materially between classic Tavor and MemFree Arbel/Sinai. Firmware age warnings are informational only.
- Study notes: `mthca_dev_lim()` converts firmware limits into driver-facing caps and derives `device_cap_flags`; profile values are forced to powers of two by `mthca_validate_profile()` before PCI registration.
