# Research: sources/bpf-next/drivers/net/fddi/skfp/ess.c

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/ess.c`
- Purpose/integration: ESS implementation of SMT RAF synchronous-bandwidth handling; validates/request/reply RAF frames, updates SBA-related MIB values, and reconfigures MAC FIFO/TSYNC for synchronous traffic.
- Important symbols/deps: `ess_raf_received_pack()` dispatches `REQUEST_ALLOCATION`, `CHANGE_ALLOCATION`, and `REPORT_ALLOCATION`; `process_bw_alloc()` computes `sync_bw` from payload/overhead and `fddiMACT_Neg`, then calls `ess_config_fifo()` and `set_formac_tsync()`; `ess_send_alc_req()`/`ess_send_response()` build RAF frames with SMT parameters `P0015`..`P3210`.
- Risks/study notes: compiled only with `ESS` and excluded by `SLIM_SMT`; allocation checks are intentionally shallow (`payload <= MAX_PAYLOAD`, `overhead <= 5000`), and comments show disabled `smt_set_obj()` validation; local SBA mode bypasses network send and queues a single pending reply, so reply loss is possible if `sba_reply_pend` is already occupied.
