# Research: sources/bpf-next/drivers/infiniband/sw/siw/siw_qp_rx.c

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_qp_rx.c`
- Purpose: receive-path engine for TCP-delivered iWARP traffic. It parses FPDUs, validates DDP/RDMAP headers, places payload into target memory, handles SEND/WRITE/RREQ/RRESP/TERMINATE opcodes, verifies CRC, and completes/fails RDMA messages.
- Important symbols/configuration: `siw_tcp_rx_data()` is the main per-SKB state machine; `siw_proc_send()`, `siw_proc_write()`, `siw_proc_rresp()`, `siw_proc_rreq()`, `siw_proc_terminate()` are opcode handlers; `siw_rdmap_complete()` finalizes messages and drives completions or follow-on read responses.
- Dependencies/integration: uses `iwarp_pktinfo[]`, memory validation helpers from `siw_mem.c`, SRQ/RQ state, and CM/QP error reporting hooks. Called from socket callbacks installed by CM/QP code.
- Risks: highly stateful across fragmented headers/data/trailers and across tagged vs untagged message streams. Bugs here become protocol violations, memory corruption, or stuck ORQ/IRQ state. CRC handling differs for kernel vs user buffers to avoid races with concurrent user writes.
- Study notes: track `srx->state`, `fpdu_part_rcvd/rem`, `frx->first_ddp_seg/more_ddp_segs`, and `ddp_msn/ddp_stag/ddp_to`; those fields explain nearly all control flow.
