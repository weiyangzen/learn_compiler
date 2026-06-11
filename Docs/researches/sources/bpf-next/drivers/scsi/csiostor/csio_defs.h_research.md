# Research: sources/bpf-next/drivers/scsi/csiostor/csio_defs.h

Source group: `group-003191-9bb44fbe00ad`
Grouped report: `Docs/researches/groups/group-003191-9bb44fbe00ad_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_defs.h`
- Purpose: common low-level definitions, helper macros, and a tiny reusable state-machine abstraction.
- Important symbols: stats helpers `CSIO_INC_STATS`/`CSIO_DEC_STATS`, `CSIO_VALID_WWN`, `CSIO_WORD_TO_BYTE`, fallback `readq`/`writeq`, list helpers, lnode event enum `csio_ln_ev`, `struct csio_sm`, and state-machine helpers `csio_set_state`, `csio_init_state`, `csio_post_event`, `csio_get_state`, `csio_match_state`, plus `CSIO_ASSERT`.
- Dependencies: generic kernel headers only.
- Integration role: shared utility header for the entire `csiostor` driver, especially its homegrown state-machine pattern.
- Risks: the state-machine typing is intentionally loose and reused via casts, so compile-time type safety is minimal; `CSIO_INC_STATS(elem, val)` ignores any numeric increment and always does `field++`; the fallback `readq`/`writeq` performs split 32-bit accesses and assumes that is acceptable on the target architecture.
- Study notes: this header explains the coding style of the rest of `csiostor`: heavy macro use, list-based state machines, and assert-driven invariants.
