## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_tid.h`
- Purpose: defines the `hfi1_tid` tracepoint family for TID RDMA, expected receive TID programming, OPFN negotiation, sender/responder state, flow/page/TID-entry dumps, and error paths.
- Important symbols: `tidtype_name/show_tidtype`, many shared `*_PRN` format macros, helper declarations `hfi1_trace_get_tid_ctrl/len/idx()`, and a large set of `DECLARE_EVENT_CLASS` templates reused by `DEFINE_EVENT` instances.
- Dependencies: Linux tracepoint machinery plus HFI1/RDMA-private types from `hfi.h` such as `struct rvt_qp`, `struct hfi1_qp_priv`, `struct tid_rdma_flow`, `struct tid_rdma_request`, `DD_DEV_ENTRY`, and `dd_from_ibdev()`.
- Integration role: this is observability infrastructure only; runtime TID RDMA and expected-receive code can emit stable structured diagnostics without duplicating formatting logic.
- Risks/study notes: several events directly expose internal state-machine fields, so field/layout drift in `hfi1_qp_priv` or TID structs will silently desync traces. `hfi1_responder_info_template` declares `r_nak_state` but does not assign or print it, which looks like stale or incomplete instrumentation.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_tx.h`
- Purpose: defines the `hfi1_tx` tracepoint family for PIO/SDMA transmit activity, queue sleep/wakeup, user SDMA request/completion/header tracing, SDMA engine state, buffer control tables, send completions, and IPoIB TX queue behavior.
- Important symbols: `parse_sdma_flags()`, `print_u32_array()`, `USDMA_HDR_FORMAT`, `SDMA_UREQ_FMT`, `show_usdma_complete_state()`, `hfi1_qpsleepwakeup_template`, `hfi1_sdma_descriptor`, `hfi1_sdma_user_header[_ahg]`, `hfi1_qp_send_completion`, and the IPoIB templates.
- Dependencies: `hfi.h`, `mad.h`, `sdma.h`, `ipoib.h`, `user_sdma.h`, SDMA descriptor field macros, packet header structs, and trace helpers like `DD_DEV_ENTRY`.
- Integration role: central transmit-side diagnostics spanning kernel verbs, user SDMA, and IPoIB; lets developers correlate descriptor programming, request parsing, completion states, and queue backpressure.
- Risks/study notes: some trace events copy variable-length arrays into fixed trace storage, e.g. `hfi1_sdma_user_header_ahg` stores up to 10 `u32`s and assumes caller-bounded `len`. The `CONFIG_HFI1_DEBUG_SDMA_ORDER` split changes trace payload shape, so tooling must handle both variants.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/uc.c`
- Purpose: implements unreliable connected transport send construction (`hfi1_make_uc_req`) and receive handling (`hfi1_uc_rcv`) for SEND and RDMA WRITE traffic.
- Important symbols/configuration: `OP(x)` maps to UC opcodes; `hfi1_make_uc_req()` drives the sender state machine across `SEND_FIRST/MIDDLE/LAST` and `RDMA_WRITE_*`; `hfi1_uc_rcv()` validates PSN/opcode sequencing, copies payload into SGEs, and produces `ib_wc` completions.
- Dependencies: `hfi.h`, `verbs_txreq.h`, `qp.h`, rdmavt helpers (`rvt_get_swqe_ptr`, `rvt_send_complete`, `rvt_get_rwqe`, `rvt_copy_sge`, `rvt_put_ss`), AH/GRH helpers, SDMA wait checks, and shared packet-header builders.
- Integration role: UC shares the common HFI1 verbs send engine and packet receive dispatch from `verbs.c`, but keeps UC-specific state progression and no-ACK/no-retry semantics here.
- Risks/study notes: send-side error flushing is blocked if SDMA work is pending, so ordering depends on `priv->s_iowait`. Receive-side length validation differs between send and RDMA-write paths, and 16B packets rely on `extra_byte`/padding accounting being consistent with the hardware receive format.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/ud.c`
- Purpose: implements unreliable datagram send/receive support, including loopback delivery, 9B/16B header construction, management-packet special cases, permissive-LID handling, and CNP generation helpers.
- Important symbols/configuration: `hfi1_make_ud_req_tbl[]` dispatches by header type; `ud_loopback()` injects same-HFI UD traffic directly into the receive path; `hfi1_make_ud_req_9B()` and `_16B()` build LRH/BTH/DETH or FM management headers; `hfi1_lookup_pkey_idx()`, `opa_smp_check()`, `return_cnp()` and `return_cnp_16B()` implement control-plane rules.
- Dependencies: `hfi.h`, `mad.h`, `verbs_txreq.h`, `trace_ibhdrs.h`, `qp.h`, GRH/AH helpers, pkey/qkey validators, send-context allocation, and receive CQ helpers.
- Integration role: this is the UD-specific half of the verbs transport; `verbs.c` calls `hfi1_make_ud_req()` on send and `hfi1_ud_rcv()` on receive after opcode/QP dispatch.
- Risks/study notes: loopback temporarily drops `s_lock`, calls into receive processing, then reacquires it; correctness depends on the saved `ps->flags` and send ordering checks around pending SDMA. The 16B path mutates GRH-related addressing for OPA-vs-IB GID compatibility, which is subtle and worth tracing alongside actual packet formats.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/user_exp_rcv.c`
- Purpose: manages userspace expected-receive buffer registration: pinning pages, grouping physically contiguous ranges, programming receive-array/TID entries, tracking them with MMU interval notifiers, and tearing them down on explicit unmap or MMU invalidation.
- Important symbols/configuration: `hfi1_user_exp_rcv_init/free/setup/clear/invalid()`, `find_phys_blocks()`, `program_rcvarray()`, `set_rcvarray_entry()`, `unprogram_rcvarray()`, `tid_rb_invalidate()`, `tid_cover_invalidate()`, and notifier op tables `tid_mn_ops` / `tid_cover_ops`.
- Dependencies: `mmu_rb.h`, `user_exp_rcv.h`, `trace.h`, DMA mapping APIs, page-pinning helpers from `user_pages.c`, expected-receive group/list primitives from included headers, and MMU interval notifier APIs.
- Integration role: provides the userspace-facing expected-receive cache mechanism underneath HFI1 contexts/subcontexts, including per-process limits and event notification of invalidated TIDs.
- Risks/study notes: `set_rcvarray_entry()` DMA-maps `__va(page_to_phys(pages[0]))` for `npages * PAGE_SIZE`, so correctness depends on `find_phys_blocks()` having created truly contiguous page runs and on direct-map accessibility. Setup has a wide partial-success surface: it can pin pages, reserve TID quota, program only some entries, then roll back through `hfi1_user_exp_rcv_clear()`.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/user_exp_rcv.h`
- Purpose: declares the userspace expected-receive data structures and public entry points used by the caching/invalidating code.
- Important symbols: `struct tid_pageset`, `struct tid_user_buf`, `struct tid_rb_node`, `num_user_pages()`, `mm_from_tid_node()`, and the exported setup/clear/invalid/free/init functions.
- Dependencies: `hfi.h`, `exp_rcv.h`, MMU interval notifiers, `struct tid_group`, DMA/page types, and file/context types supplied by HFI1 core headers.
- Integration role: shared contract between the implementation in `user_exp_rcv.c` and the rest of the HFI1 userspace path.
- Risks/study notes: `tid_rb_node.pages[] __counted_by(npages)` makes the flexible array layout explicit; callers must keep `npages` accurate. `num_user_pages()` assumes `len > 0`, which matches the `.c` side validation.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/user_pages.c`
- Purpose: centralizes page-pinning policy and wrappers around long-term GUP pin/unpin for HFI1 user buffers.
- Important symbols/configuration: module parameter `cache_size` in MB, `hfi1_can_pin_pages()`, `hfi1_acquire_user_pages()`, and `hfi1_release_user_pages()`.
- Dependencies: Linux MM/GUP APIs, `mm->pinned_vm`, `RLIMIT_MEMLOCK`, `CAP_IPC_LOCK`, and `hfi.h` for device/context counts.
- Integration role: shared policy layer used by buffer-caching features such as expected receive and user SDMA pinning, enforcing both global cache-size and RLIMIT-based limits before pages are pinned.
- Risks/study notes: the per-context RLIMIT heuristic assumes one cache per context and one process effectively owning the context; the comment explicitly calls out reduced effectiveness if multiple contexts or processes share usage unevenly.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/user_sdma.c`
- Purpose: implements userspace SDMA request parsing, validation, queue allocation/free, packetization, AHG-based header updates, submission to SDMA engines, deferred wakeup handling, and completion-ring state updates.
- Important symbols/configuration: module params `sdma_comp_size` and `initial_pkt_count`; queue lifecycle via `hfi1_user_sdma_alloc_queues()` / `_free_queues()`; request entrypoint `hfi1_user_sdma_process_request()`; packet builders `compute_data_length()`, `set_txreq_header()`, `set_txreq_header_ahg()`, `user_sdma_send_pkts()`; completion callback `user_sdma_txreq_cb()`.
- Dependencies: `hfi.h`, `sdma.h`, `user_sdma.h`, `common.h`, `trace.h`, SDMA/AHG APIs, header-format macros, pinning/system-pinning helpers, and egress pkey/VL validation from the broader HFI1 stack.
- Integration role: this is the kernel half of the userspace fast-send path, turning a user-provided header template plus IOV/TID metadata into validated SDMA work and completion-ring state transitions.
- Risks/study notes: request parsing is intentionally defensive because user space supplies headers directly. AHG and non-AHG paths update PSN/KDETH differently; the non-AHG path uses `set_pkt_bth_psn()`, while the AHG path does raw PSN arithmetic, so expected-receive sequencing is a key area to audit. `dlid_to_selector()` uses unsynchronized static state, which is lightweight but not obviously race-free.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/user_sdma.h`
- Purpose: declares the userspace SDMA ABI helpers, queue/request structures, and small header-manipulation utilities.
- Important symbols/configuration: request field extractors `req_opcode/version/iovcnt`, `AHG_KDETH_*`, `PBC2LRH/LRH2PBC`, `ahg_header_set()`, `TXREQ_FLAGS_REQ_ACK`, `TXREQ_FLAGS_REQ_DISABLE_SH`, `enum pkt_q_sdma_state`, and the main structs `hfi1_user_sdma_pkt_q`, `hfi1_user_sdma_comp_q`, `user_sdma_request`, `user_sdma_txreq`.
- Dependencies: `common.h`, `iowait.h`, `user_exp_rcv.h`, `mmu_rb.h`, `pinning.h`, `sdma.h`, Linux wait/device headers, and packet header definitions from the HFI1 core.
- Integration role: shared type layer for `user_sdma.c` and any callers allocating queues or consuming completion entries.
- Risks/study notes: several structs are cacheline-aligned because fields are touched from both process and interrupt context. `MAX_VECTORS_PER_REQ` and `MAX_PKTS_PER_QUEUE` are hard limits that shape both validation and fairness.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/verbs.c`
- Purpose: core verbs integration layer for HFI1: device registration, transport opcode dispatch, send path selection (PIO vs SDMA), packet handling, pkey enforcement, tx descriptor construction, completion handling, and hardware-stat plumbing.
- Important symbols/configuration: many module params (`lkey_table_size`, `max_*`, `piothreshold`, `sge_copy_mode`, `wss_*`); opcode tables `ib_hfi1_wc_opcode`, `hdr_len_by_opcode`, `opcode_handler_tbl`, `pio_opmask`; receive dispatchers `hfi1_ib_rcv()`, `hfi1_16B_rcv()`, `hfi1_kdeth_*_rcv()`; send path `hfi1_verbs_send()`, `_send_dma()`, `_send_pio()`; registration via `hfi1_register_ib_device()`.
- Dependencies: RDMA core/rdmavt APIs, HFI1 device/port/QP infrastructure, trace hooks, SDMA and PIO machinery, sysfs/debugfs/fault hooks, and management helpers.
- Integration role: this is the top-level verbs bridge between the HFI1 driver and rdma-core/rdmavt; most other files here plug into tables or callbacks registered from this file.
- Risks/study notes: behavior is heavily table-driven, so opcode/length/handler mismatches are high-impact. `egress_pkey_check()` is enforced once per user-SDMA request but per-packet for kernel verbs, which is intentional and worth remembering when comparing paths. The global counter-description caches (`dev_cntr_descs`, `port_cntr_descs`) are shared process-wide and tied to register/unregister lifetime.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/verbs.h`
- Purpose: main HFI1 verbs private header; defines transport constants, HFI1-specific QP private state, packet/header structs, send-state structs, helpers, and prototypes shared across the verbs transport implementation.
- Important symbols/configuration: `HFI1_UVERBS_ABI_VERSION`, `HFI1_MAX_RDMA_ATOMIC`, `RC_OP/UC_OP`, `struct hfi1_16b_header`, `struct hfi1_opa_header`, `struct hfi1_ahg_info`, `struct hfi1_qp_priv`, `struct hfi1_pkt_state`, PSN helpers `cmp_psn()/mask_psn()/delta_psn()`, TID flow helpers `full_flow_psn()`, and the exported function prototypes.
- Dependencies: Linux kernel primitives, RDMA headers, HFI1 `iowait.h`, `tid_rdma.h`, `opfn.h`, and many core driver types forward-declared here.
- Integration role: the shared contract for `verbs.c`, `uc.c`, `ud.c`, RC/TID-RDMA code elsewhere, and trace headers that need access to private transport state.
- Risks/study notes: `struct hfi1_qp_priv` packs many state machines into one object; trace code and send/receive logic depend on the exact meaning of these fields. `PSN_MASK` is 31 bits here, while some paths also mention extended PSN support, so PSN handling must be read in conjunction with capability checks in the `.c` files.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/verbs_txreq.c`
- Purpose: manages allocation, cleanup, and waiter wakeups for `verbs_txreq` objects used by the kernel verbs send path.
- Important symbols: `hfi1_put_txreq()`, `__get_txreq()`, `verbs_txreq_init()`, `verbs_txreq_exit()`, and the slab-cache name length `TXREQ_LEN`.
- Dependencies: `hfi.h`, `verbs_txreq.h`, `qp.h`, `trace.h`, SDMA cleanup, MR reference management, and the device-wide `txwait` seqlock/list in `struct hfi1_ibdev`.
- Integration role: a small but central resource manager beneath `get_txreq()`/send code in UC/UD/RC paths; also wakes the next QP blocked on txreq memory when one is returned.
- Risks/study notes: wait-list manipulation spans seqlock-protected fast paths plus QP reference pinning via `rvt_get_qp()`. `hfi1_put_txreq()` performs both DMA cleanup and waiter wakeup, so callers must not touch `tx` after return.
