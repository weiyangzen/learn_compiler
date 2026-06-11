# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_spq.c

Source group: `group-002622-0175b7612983`
Grouped report: `Docs/researches/groups/group-002622-0175b7612983_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_spq.c`
- Purpose: implements the slow-path transport itself: SPQ ring allocation/setup/posting, EQ allocation/completion dispatch, blocking completion waits, async callback registration, and ConsQ setup.
- Important symbols: `qed_spq_blocking_cb()`, `__qed_spq_block()`, and `qed_spq_block()` implement synchronous wait semantics with memory-ordering, sleep/poll fallback, MCP drain, and hardware error notification; `qed_spq_fill_entry()` finalizes completion behavior; `qed_spq_hw_initialize()` and `qed_spq_hw_post()` bind the ring to firmware context and ring the doorbell.
- Queue mechanics: `qed_spq_get_entry()` draws from a fixed DMA-backed pool or allocates an overflow entry for `unlimited_pending`; `qed_spq_add_entry()` may copy an overflow entry into a ring-backed slot while preserving the DMA payload pointer; `qed_spq_pend_post()` and `qed_spq_post_list()` move requests from pending lists into the hardware ring.
- Completion handling: `qed_eq_completion()` consumes event ring entries and dispatches either async protocol callbacks or `qed_spq_completion()`; `qed_spq_comp_bmap_update()` uses a bitmap keyed by echo modulo ring size to safely advance the SPQ consumer when completions arrive out of order.
- Dependencies: leans on `qed_chain` for ring management, `qed_int` for interrupt callback registration, `qed_cxt` for CID/context programming, `qed_mcp`/`qed_hw` for drain and error reporting, and protocol-specific completion consumers such as `qed_eth_cqe_completion()`.
- Integration role: all higher-level ramrod builders eventually funnel through `qed_spq_post()`. EQ completion also re-triggers pending SPQ posting, so completion processing is part of forward progress for queued commands.
- Risks: the overflow-entry path is subtle. For `EBLOCK`, `post_ent` preserves the actual ring-backed entry while the heap entry survives long enough for blocking wait; wrong cleanup would double-free or leak. The out-of-order bitmap uses `echo % SPQ_RING_SIZE`, so correctness depends on the ring and echo cycling assumptions remaining aligned. Recovery short-circuiting in `qed_spq_post()` can report success without actual posting for some protocols.
- Study notes: read in order `qed_spq_setup()` -> `qed_spq_post()` -> `qed_eq_completion()` -> `qed_spq_completion()`. That shows the full request/doorbell/completion lifecycle and why `completion_pending` plus the bitmap are both needed.
