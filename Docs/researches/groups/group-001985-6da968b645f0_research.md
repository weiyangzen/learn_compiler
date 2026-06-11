## `sources/bpf-next/drivers/infiniband/hw/hfi1/tid_rdma.c`
- Purpose: core HFI1 TID RDMA implementation for both READ and WRITE. It negotiates capability (`tid_rdma_conn_*`), upgrades qualifying RDMA ops into TID RDMA, allocates/reclaims hardware flow and receive-array resources, builds/sends protocol packets, and handles requester/responder receive paths including ACK/NAK/RESYNC/retry.
- Important symbols/config: protocol limits and wire layout live here: `TID_RDMA_*_SEGS_PER_REQ`, `MAX_REQ`, `MAX_FLOWS`, `MAX_TID_FLOW_PSN`, `GENERATION_MASK`, `KERN_GENERATION_RESERVED`, `TID_RDMA_JKEY`, and OPFN bitfield masks/shifts. Flow-table CSR bits (`RCV_TID_FLOW_TABLE_*`) define how hardware flow entries are programmed.
- Data-path structure: READ path centers on `hfi1_build_tid_rdma_read_req/packet`, `hfi1_rc_rcv_tid_rdma_read_req`, `hfi1_build_tid_rdma_read_resp`, `hfi1_rc_rcv_tid_rdma_read_resp`. WRITE path centers on `hfi1_build_tid_rdma_write_req`, `hfi1_rc_rcv_tid_rdma_write_req`, `hfi1_build_tid_rdma_write_resp`, `hfi1_build_tid_rdma_packet`, `hfi1_rc_rcv_tid_rdma_write_data`, `hfi1_rc_rcv_tid_rdma_ack`, and `hfi1_rc_rcv_tid_rdma_resync`.
- Resource management: `hfi1_kern_setup_hw_flow()/clear_hw_flow()` manage hardware flow slots; `hfi1_kern_exp_rcv_setup()/clear()/clear_all()` manage per-segment TID receive-array programming; page discovery and DMA mapping run through `kern_find_pages`, `tid_rdma_find_phys_blocks_{4k,8k}`, `dma_map_flow`, `kern_alloc_tids`, and `kern_program_rcvarray`.
- Dependencies/integration: tightly coupled to `hfi1_qp_priv`, `rvt_qp`, ack queues, send engine, expected receive/TID-group lists, workqueues, timers, DMA APIs, and tracepoints. `hfi1_qp_priv_init/free`, `setup_tid_rdma_wqe`, `hfi1_make_tid_rdma_pkt`, and `hfi1_handle_kdeth_eflags` are key integration hooks.
- Concurrency/risk notes: lock ordering is explicit (`s_lock` before `exp_lock`, plus `r_lock` in some receive paths). Correctness depends on circular-buffer invariants (`setup_head`, `clear_tail`, `flow_idx`, `acked_tail`), RCU lifetime for negotiated remote params, balanced DMA unmap on all exits, and subtle SW/HW PSN fallback during FECN/sequence errors. RESYNC and retry timers (`hfi1_tid_timeout`, `hfi1_tid_retry_timeout`) are especially stateful and worth tracing carefully.
- Study notes: read in phases: 1. OPFN negotiation/init, 2. QP-private setup, 3. flow/TID allocator helpers, 4. READ protocol, 5. WRITE protocol, 6. error/retry/RESYNC, 7. send scheduling (`hfi1_do_tid_send`, `hfi1_schedule_tid_send`).

## `sources/bpf-next/drivers/infiniband/hw/hfi1/tid_rdma.h`
- Purpose: public header for the HFI1 TID RDMA subsystem. It defines protocol constants, per-request/per-flow state, overloaded `s_flags` bits, and exported entry points used by the rest of the driver.
- Important symbols/config: `TID_RDMA_{MIN,MAX}_SEGMENT_SIZE`, `TID_RDMA_MAX_PAGES`, `TID_RDMA_SEGMENT_SHIFT`, `HFI1_TID_RDMA_WRITE_CNT`, and circular helpers `CIRC_ADD/NEXT/PREV`. `MAX_FLOWS` users rely on power-of-two behavior.
- State model: `struct tid_rdma_params` holds negotiated local/remote capability; `struct tid_rdma_request` tracks segment windowing and progress; `struct flow_state` and `struct tid_rdma_flow` hold per-segment packet/TID metadata; `enum tid_rdma_req_state` and `enum tid_rnr_nak_state` encode protocol progress.
- Dependencies/integration: includes `common.h` and `linux/circ_buf.h`, references core HFI1/RVT types (`rvt_qp`, `rvt_swqe`, `rvt_ack_entry`, `hfi1_ctxtdata`, `tid_group`). This header is the contract between TID RDMA logic and the rest of RC send/receive code.
- Risks/study notes: the bit allocations in overloaded `s_flags` must stay synchronized with the base RVT/HFI1 flag layout comments; request/flow counters are interdependent and easy to misuse. `hfi1_setup_tid_rdma_wqe()` shows the admission gate for converting normal RDMA ops into TID RDMA.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace.c`
- Purpose: implementation for packet/trace formatting helpers and trace-level wrapper functions. It converts IB/OPA/TID RDMA headers into human-readable trace output.
- Important symbols: `__get_ib_hdr_len`, `__get_16b_hdr_len`, `hfi1_trace_packet_hdr_len`, `hfi1_trace_fmt_lrh`, `hfi1_trace_fmt_rest`, and especially `parse_everbs_hdrs()`, which formats standard RC/UC/UD plus TID RDMA opcodes (`WRITE_REQ/RESP/DATA`, `READ_REQ/RESP`, `ACK`, `RESYNC`).
- Dependencies/integration: depends on `trace.h`, `exp_rcv.h`, `ipoib.h`, header layout helpers/macros like `KDETH_GET`, `EXP_TID_GET`, `ib_bth_get_*`, and symbolic opcode tables declared in trace headers. The `__hfi1_trace_fn(...)` expansions here back the debug macros from `trace_dbg.h`.
- Trace ABI role: the strings and field ordering here determine what ftrace/perf users see for TID RDMA packets and debug channels; `hfi1_trace_print_rsm_hist()` also exposes a static histogram view via tracepoints.
- Risks/study notes: formatting code must stay aligned with wire/header struct definitions and opcode tables; drift here will mislead debugging without breaking compile. `parse_everbs_hdrs()` is the best place to study the expected visible shape of each TID RDMA packet type.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace.h`
- Purpose: umbrella trace include for the HFI1 driver.
- Important symbols: `packettype_name()` / `show_packettype()` provide symbolic decode for RHF receive types.
- Dependencies/integration: includes all trace subsystems in one place: debug, misc, context, IB headers, RC, RX, TX, MMU, iowait, and TID-specific trace definitions. `tid_rdma.c` includes this header directly.
- Risks/study notes: mostly glue, but include composition matters because tracepoint headers depend on shared helpers and `TRACE_INCLUDE_*` patterns.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_ctxts.h`
- Purpose: tracepoint definitions for context-level state.
- Important events: `hfi1_uctxtdata` logs runtime receive/PIO context state; `hfi1_ctxt_info` logs static context sizing; `ctxt_rsm_hist` emits the receive-side histogram string built in `trace.c`.
- Dependencies/integration: includes `hfi.h`, uses `DD_DEV_ENTRY/DD_DEV_ASSIGN`, `get_hdrq_cnt()`, and `struct hfi1_ctxt_info`. `trace.c` supplies `hfi1_trace_print_rsm_hist()`.
- Binary/tooling role: defines a stable-ish trace payload schema for context inspection through Linux tracepoints.
- Risks/study notes: these events are diagnostic only, but the payload fields mirror driver-internal context layout closely, so field drift changes observability.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_dbg.h`
- Purpose: generic debug trace infrastructure for categorized driver log streams.
- Important symbols: `DECLARE_EVENT_CLASS(hfi1_trace_template)`, `__hfi1_trace_def`, `__hfi1_trace_fn`, and front-end macros `hfi1_cdbg()` / `hfi1_dbg()`. Levels include `AFFINITY`, `PKT`, `PROC`, `SDMA`, `TID`, `MMU`, `IOCTL`, etc.
- Dependencies/integration: relies on Linux tracepoint support and `struct va_format`; concrete function bodies are emitted in `trace.c`. This is the basis for many `trace_hfi1_msg_*` style diagnostics used by `tid_rdma.c`.
- Risks/study notes: varargs trace plumbing is compile-time macro heavy; output can become noisy or truncated for long strings. It is instrumentation, not control flow.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_ibhdrs.h`
- Purpose: tracepoint definitions and helper declarations for decoding input/output IB/OPA headers, including TID RDMA packets.
- Important symbols/config: `show_ib_opcode()` includes all TID RDMA opcodes alongside regular RC/UC/UD ones. `hfi1_input_ibhdr_template` and `hfi1_output_ibhdr_template` capture header fields plus a dynamic copy of the extended headers.
- Dependencies/integration: uses `hfi.h` plus formatter/parser helpers implemented in `trace.c`. Both receive-path and transmit-path instrumentation flow through these templates.
- Binary/tooling role: dynamic-array capture of extended headers plus symbolic formatting makes this the main tracepoint ABI for packet inspection.
- Risks/study notes: helper-computed header lengths must remain correct for 9B vs 16B and FM vs IB-local layouts; otherwise trace consumers will see corrupted extended-header dumps.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_iowait.h`
- Purpose: tracepoint definitions for iowait flag transitions.
- Important events: `hfi1_iowait_set` and `hfi1_iowait_clear`, both instantiated from `hfi1_iowait_template`.
- Dependencies/integration: includes `iowait.h` and `verbs.h`; logs wait object address, current flags, changed flag bit, and owning QP number via `iowait_to_qp()`. Relevant to `hfi1_schedule_tid_send()` and mixed IB/TID scheduling.
- Risks/study notes: small but useful when debugging stalled send progress or pending-flag churn between normal RC and TID RDMA send engines.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_misc.h`
- Purpose: miscellaneous tracepoints for interrupts, CSR writes, and optional fault-injection visibility.
- Important events: `hfi1_interrupt`, `hfi1_write_rcvarray`, and under `CONFIG_FAULT_INJECTION`, `hfi1_fault_opcode` and `hfi1_fault_packet`.
- Dependencies/integration: uses interrupt-source naming callbacks, RHF helpers, and device macros from `hfi.h`. `hfi1_write_rcvarray` is relevant to low-level receive-array/TID programming observability.
- Risks/study notes: fault events are conditional and may not exist in all builds; otherwise this file is mostly debug surface, not protocol logic.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_mmu.h`
- Purpose: MMU notifier / RB-tree lifetime tracing.
- Important events: `hfi1_mmu_rb_insert`, `hfi1_mmu_rb_search`, `hfi1_mmu_mem_invalidate`, `hfi1_mmu_rb_evict`, `hfi1_mmu_release_node`.
- Dependencies/integration: logs `struct mmu_rb_node` address/length/refcount and search ranges. Useful where user-memory registration and invalidation interact with RDMA mappings.
- Risks/study notes: no direct TID RDMA logic here, but it is relevant background when studying page lifetime and invalidation around DMA-backed RDMA buffers.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_rc.h`
- Purpose: RC transport tracepoints for send/ack/error/completion paths.
- Important events: `hfi1_sendcomplete`, `hfi1_ack`, `hfi1_rcv_error`, `hfi1_rc_completion`, and `hfi1_rc_ack_do`. Payload includes QP number plus PSN and several sender/receiver PSN fields.
- Dependencies/integration: heavily aligned with `rvt_qp` RC state machine. `tid_rdma.c` uses many of the same QP fields, so these events help correlate TID-specific behavior with the base RC transport.
- Risks/study notes: this is the generic RC lens; use it together with TID tracepoints to distinguish transport-level retries/errors from TID flow/resource issues.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_rx.h`
- Purpose: receive-path tracepoints for raw receive headers, receive interrupts, and MMU invalidate notifications.
- Important events: `hfi1_rcvhdr`, `hfi1_receive_interrupt`, and `hfi1_mmu_invalidate`.
- Dependencies/integration: uses RHF helpers and `hfi.h` types. `hfi1_rcvhdr` exposes `etype`, lengths, eager index, and error flags, which is useful when following TID RDMA packets across EXPECTED/EAGER/ERROR receive paths.
- Risks/study notes: diagnostic only, but especially valuable for TID RDMA because protocol behavior changes depending on `RHF_RCV_TYPE_EXPECTED` vs `RHF_RCV_TYPE_EAGER` during FECN/error fallback.
