## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/sge.c`
- Purpose: core SGE datapath/lifecycle code for Chelsio NIC queues. It owns RX free-list refill/consume, TX descriptor production/reclaim, DMA mapping, interrupt/NAPI response processing, queue allocation/free, timers, and specialized paths for VF TX, PTP, FCoE, TLS/IPsec offload handoff, and Ethernet-offload TX.
- Important symbols/configuration: queue sizing/tuning macros like `RX_COPY_THRES`, `RX_PULL_LEN`, `RX_PKT_SKB_LEN`, `MAX_TX_RECLAIM`, `MAX_RX_REFILL`, `TXQ_STOP_THRES`; RX buffer metadata packed into low DMA bits via `RX_BUF_FLAGS`/`RX_UNMAPPED_BUF`; descriptor math helpers `sgl_len()`, `flits_to_desc()`, `is_eth_imm()`, `calc_tx_flits()`; queue state helpers `txq_avail()`, `fl_cap()`, `fl_starving()`, `reclaimable()`.
- Key implementation areas: `cxgb4_map_skb()`/`unmap_skb()` manage DMA segments; `free_tx_desc()` and `reclaim_completed_tx()` retire TX work; `refill_fl()` allocates/mapping RX pages and rings FL doorbells; `cxgb4_write_sgl()` and `cxgb4_inline_tx_skb()` serialize packet payloads into WRs with wraparound handling; `cxgb4_eth_xmit()`, `cxgb4_vf_eth_xmit()`, `cxgb4_ethofld_xmit()`, `ofld_xmit()` are the main send paths; `t4_ethrx_handler()` and `process_responses()` are the main receive/completion paths; `t4_sge_alloc_*()` and `free_*()` own queue creation/destruction.
- Dependencies/integration: tightly coupled to Linux networking (`sk_buff`, GRO, NAPI, VLAN, checksum offload, busy-poll), Linux DMA/page APIs, and Chelsio firmware/register interfaces from `cxgb4.h`, `t4_regs.h`, `t4_values.h`, `t4_msg.h`, `t4fw_api.h`. Runtime behavior is chip-version gated throughout via `CHELSIO_CHIP_VERSION()` and `is_t4()`.
- Risks: heavy reliance on exact ring wraparound math, endianness, and manual credit accounting; low DMA-address bits are overloaded with software/hardware flags and assume alignment plus fixed buffer-size indices; concurrency spans TX queue locks, tasklets, timers, NAPI, and `spin_lock_bh`; many correctness-critical branches are chip- or feature-specific; several comments note assumptions/limitations, especially buffer-size register indexing and congestion/timer behavior.
- Study notes: trace TX from `t4_start_xmit()` to `cxgb4_eth_xmit()`/variants, then to `cxgb4_ring_tx_db()` and reclaim paths; trace RX from interrupt/NAPI into `process_responses()` and `t4_ethrx_handler()`; queue provisioning starts at `t4_sge_init()` and `t4_sge_alloc_rxq()`/`t4_sge_alloc_eth_txq()`.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/smt.c`
- Purpose: manages SMT (Source MAC Table) entries used for switching filters/rules.
- Important symbols/configuration: `t4_init_smt()` allocates a 256-entry table and initializes per-entry locks/refcounts; `find_or_alloc_smte()` finds a reusable switching entry with matching source MAC or the first free slot; `t4_smt_alloc_switching()` reserves an entry, marks it `SMT_STATE_SWITCHING`, stores `pfvf`/`src_mac`, and programs hardware; `cxgb4_smt_release()` decrements refs and returns unused entries to `SMT_STATE_UNUSED`.
- Firmware integration: `write_smt_entry()` builds `CPL_SMT_WRITE_REQ`; T4/T5 program SMT in paired rows (`row = idx >> 1`, neighbor MAC copied from adjacent slot), while T6 programs a single entry per row. Requests are sent through `t4_mgmt_tx()` and replies are handled by `do_smt_write_rpl()`.
- Dependencies: depends on adapter state from `cxgb4.h`, CPL/FW layout from `t4_msg.h`/`t4fw_api.h`, and register/value definitions. Uses `adapter->sge.fw_evtq.abs_id` to route SMT write replies.
- Risks: linear table scan; public allocator hardcodes `pfvf` to `0x0`; success replies do not visibly transition state beyond what allocation set, while failures mark `SMT_STATE_ERROR`; T4/T5 paired-row writes reuse adjacent cached MAC state, so neighbor entry contents must already be coherent.
- Study notes: the lifecycle is allocate/reuse -> firmware write -> optional error mark in reply handler -> refcounted release. Compare with L2T-style resource management; the comment says this code is adapted from L2T logic.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/smt.h`
- Purpose: declares the SMT table model and public API.
- Important symbols/configuration: state enum `SMT_STATE_SWITCHING`/`SMT_STATE_UNUSED`/`SMT_STATE_ERROR`; fixed `SMT_SIZE` of 256; `struct smt_entry` stores `idx`, `pfvf`, `src_mac`, `refcnt`, and a per-entry spinlock; `struct smt_data` owns a table-wide `rwlock_t` plus a flexible array `smtab[] __counted_by(smt_size)`.
- Dependencies/integration: lightweight header used by `smt.c` and likely filter/switching code elsewhere; forward-declares `struct adapter` and `struct cpl_smt_write_rpl`.
- Risks: `refcnt` is plain `int`, so callers must respect the entry lock discipline; state model is intentionally minimal and does not expose richer firmware programming states.
- Study notes: useful to read before `smt.c` because it makes the lock layering clear: table selection under `rwlock_t`, entry mutation under `spinlock_t`.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/srq.c`
- Purpose: minimal SRQ (shared receive queue) support for T6, specifically initialization of SRQ bookkeeping and parsing firmware read replies.
- Important symbols/configuration: `t4_init_srq()` allocates `struct srq_data`, stores `srq_size`, initializes a completion and mutex; `do_srq_table_rpl()` handles `cpl_srq_table_rpl`, validates `status == CPL_CONTAINS_READ_RPL`, decodes fields with `SRQT_*` macros, writes them into `s->entryp`, then completes the wait.
- Dependencies/integration: depends on `adapter->srq`, CPL field extractors from `t4_msg.h`, and the layout/types from `srq.h`. This is an async firmware-response helper, not a datapath hot path.
- Risks: `s->entryp` must already point to valid caller-owned storage when a reply arrives; no visible bounds check against `srq_size` or decoded `idx`; reply status failures only log and still complete the waiter; decoded fields are stored into relatively small integer types defined in `srq.h`.
- Study notes: to understand actual SRQ operations, find the caller that sets `entryp`, sends the SRQ table read, and waits on `comp`; only the reply-side half is visible here.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/srq.h`
- Purpose: declares SRQ data structures and reply API for the T6 SRQ helper.
- Important symbols/configuration: `SRQ_WAIT_TO` defines a 5-second wait budget; `struct srq_entry` captures decoded table state (`valid`, `idx`, `qlen`, `pdid`, `cur_msn`, `max_msn`, `qbase`); `struct srq_data` holds overall size, current destination pointer `entryp`, completion, and a mutex.
- Dependencies/integration: pairs with `srq.c`; forward-declares `struct adapter` and `struct cpl_srq_table_rpl`.
- Risks: `idx` and `qlen` are `u8`, so any wider firmware values would truncate; the API shape suggests a single in-flight read buffer (`entryp`) unless external serialization uses `lock`.
- Study notes: this header is small but important for understanding that SRQ reads are serialized through shared mutable state rather than returned directly from the reply handler.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_chip_type.h`
- Purpose: central chip-version/revision encoding helpers for T4/T5/T6.
- Important symbols/configuration: `CHELSIO_CHIP_CODE(version, revision)`, `CHELSIO_CHIP_VERSION(code)`, `CHELSIO_CHIP_RELEASE(code)`, `CHELSIO_PCI_ID_VER(__DeviceID)`; enum values `T4_A1`, `T4_A2`, `T5_A0`, `T5_A1`, `T6_A0`; convenience predicates `is_t4()`, `is_t5()`, `is_t6()`.
- Dependencies/integration: heavily used as the branch point for protocol/layout differences, especially in `sge.c` and `smt.c` where descriptor formats, doorbells, buffer semantics, and firmware commands change by generation.
- Risks: only T4/T5/T6 are represented; callers often compare `CHELSIO_CHIP_VERSION(chip) <= CHELSIO_T5`, so future chip additions would need careful audit.
- Study notes: distinguish PCI device-ID version extraction from internal encoded chip codes; many driver paths key off version only, not specific revision, so revision enums matter mainly for errata-specific code elsewhere.
