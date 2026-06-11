# Research: sources/bpf-next/drivers/infiniband/sw/siw/siw_qp_tx.c

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_qp_tx.c`
- Purpose: transmit-path engine. It turns active WQEs into iWARP FPDUs, handles inline/short-packet optimization, fragmented sends, zero-copy page splicing, READ response generation, local verbs operations, and per-CPU TX worker scheduling.
- Important symbols/configuration: `siw_qp_prepare_tx()`, `siw_prepare_fpdu()`, `siw_tx_ctrl()`, `siw_tx_hdt()` are the packet builders/senders; `siw_qp_sq_process()` is the core SQ executor; `siw_create_tx_threads()`, `siw_run_sq()`, `siw_sq_start()` implement async TX scheduling.
- Dependencies/integration: depends on memory resolution helpers, QP state/completion code, and TCP socket APIs. Integrates with `siw_get_tx_cpu()` policy from `siw_main.c`.
- Risks: mixed modes (`sendmsg`, `MSG_SPLICE_PAGES`, inline, kmap of user pages) make partial-send accounting tricky. ORQ fencing for READs and loopback READ-response races are explicitly handled and are easy areas for subtle bugs.
- Study notes: follow one outbound WR through `siw_post_send()` in `siw_verbs.c`, then `siw_activate_tx()`, then `siw_qp_sq_process()`. The comments on loopback READs explain why ORQ entries are created before transmission.
