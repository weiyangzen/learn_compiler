# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_sp.h

Source group: `group-002622-0175b7612983`
Grouped report: `Docs/researches/groups/group-002622-0175b7612983_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_sp.h`
- Purpose: public slow-path queue/event queue interface for the QLogic `qed` driver. It defines the request/completion model for firmware “ramrods”, the main SPQ/EQ/ConsQ data structures, and the exported lifecycle/posting APIs used by PF, VF, and upper protocol paths.
- Important symbols: `enum spq_mode` selects completion semantics (`BLOCK`, callback-driven `CB`, or driver-managed `EBLOCK`); `struct qed_spq_entry` is the core in-flight ramrod object; `union ramrod_data` is the ABI-facing payload union spanning Ethernet, RDMA, FCoE, iSCSI, NVMe/TCP, and VF commands; `struct qed_spq` holds queues, DMA ring backing, completion bitmap, stats, CID, and async callback table; `struct qed_sp_init_data` standardizes request initialization.
- Configuration/ABI relevance: `SPQ_RING_SIZE` derives from `CORE_SPQE_PAGE_SIZE_BYTES / sizeof(struct slow_path_element)`, so completion bitmap sizing is directly tied to firmware/HW element layout. `EQ_MAX_CREDIT`, `QED_SP_EQ_COMPLETION`, and `QED_SP_CQE_COMPLETION` are small but externally meaningful protocol constants.
- Dependencies: relies on Linux list/spinlock/slab/types primitives, `qed_chain` for ring management, `qed.h` for device context/types, and `qed_hsi.h` for the firmware-visible ramrod/event structures embedded in the union.
- Integration role: this header is the contract between generic SPQ infrastructure (`qed_spq.c`), command builders (`qed_sp_commands.c`), and subsystems like SR-IOV (`qed_sriov.c`) that initialize and post ramrods.
- Risks: `union ramrod_data` is large and layout-sensitive; any HSI mismatch can corrupt firmware commands. The same `qed_spq_entry` serves both queue bookkeeping and completion state, so misuse of `comp_mode`, `queue`, or `post_ent` can cause leaks or wrong completion cleanup.
- Study notes: follow the lifecycle `qed_sp_init_request()` -> fill `ramrod` payload -> `qed_spq_post()` -> EQ/CQE-driven `qed_spq_completion()`. Separate “request construction” from “queue/ring transport” when reading the implementation.
