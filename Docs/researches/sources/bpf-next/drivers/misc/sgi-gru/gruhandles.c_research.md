# Research: sources/bpf-next/drivers/misc/sgi-gru/gruhandles.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/gruhandles.c`
- Purpose: issues kernel-side MCS handle operations for GRU context configuration, TLB invalidation, and fault-handle commands, with timeout accounting.
- Important symbols: `cch_allocate/start/interrupt/deallocate/interupt_sync`, `tgh_invalidate`, `tfh_write_only`, `tfh_write_restart`, `tfh_user_polling_mode`, `tfh_exception`, internal `start_instruction()` and `wait_instruction_complete()`.
- Dependencies: handle layouts from `gruhandles.h`, timing via TSC, cache flush helpers.
- Integration role: execution engine for the higher-level GRU code; all handle programming funnels through here.
- Risks: timeout path panics the kernel via `report_instruction_timeout()`. `GET_MSEG_HANDLE_STATUS` assumes a fixed handle bit layout. Statistics updates are lockless except for atomics on count/total; `max` is not atomic.
- Study notes: distinction between `WRITE_ONLY` and `WRITE_RESTART` on TFH matters to fault flow. `sync_core()` after allocate/deallocate prevents speculative use of newly mapped/unmapped GSEG memory.
