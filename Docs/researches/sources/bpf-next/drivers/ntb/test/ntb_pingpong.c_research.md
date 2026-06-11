# Research: sources/bpf-next/drivers/ntb/test/ntb_pingpong.c

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/ntb/test/ntb_pingpong.c`
- **Purpose:** Very small NTB validation client that continuously exchanges doorbells, scratchpad values, and message values with a selected peer, counting completed ping-pong cycles.
- **Important symbols/config:** `unsafe` allows operation even when NTB doorbell/spad ops are flagged unsafe. `delay_ms` inserts timer-based delay between response cycles. `struct pp_ctx` stores chosen inbound/outbound DB bits, peer selection masks, timer, and counter.
- **Dependencies:** Uses NTB link/doorbell/scratchpad/message APIs, hrtimer, atomic/spinlock helpers, and debugfs.
- **Integration role:** Sanity-check tool for basic connectivity and event delivery. `pp_find_next_peer()` chooses the next available peer by link bitmap and port numbering; `pp_ping()` writes count into peer scratchpad and message register, then rings the peer doorbell; `pp_pong()` observes the response and re-arms the timer.
- **Risks:** It assumes a specific doorbell-per-port mapping (`BIT_ULL(ntb_peer_port_number(...))`) and enough valid DB bits for all peers. Message and scratchpad observations are diagnostic rather than authoritative because the code acknowledges they may diverge.
- **Study notes:** Good first read for NTB event flow because it is tiny: `pp_setup()`, `pp_ping()`, `pp_pong()`, plus `pp_check_ntb()` for capability gating.
