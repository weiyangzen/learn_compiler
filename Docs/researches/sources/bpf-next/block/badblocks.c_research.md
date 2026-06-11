# Research: sources/bpf-next/block/badblocks.c

Source group: `group-000960-08d1b3e6b996`
Grouped report: `Docs/researches/groups/group-000960-08d1b3e6b996_research.md`

## `sources/bpf-next/block/badblocks.c`
Core implementation of the block layer’s bad-block table: range insertion, clearing, querying, sysfs serialization, and lifecycle management. The file is algorithm-heavy and explicitly documents its range-merging/overwriting model.

Important symbols:
- Search helpers: `prev_by_hint()`, `prev_badblocks()` find the relevant existing extent, with a fast-path hint to reduce repeated binary searches.
- Merge/overwrite helpers: `can_merge_front()`, `front_merge()`, `can_combine_front()`, `front_combine()`, `can_front_overwrite()`, `front_overwrite()`, `try_adjacent_combine()`.
- Clear helpers: `front_clear()`, `front_splitting_clear()`.
- Public API: `badblocks_check()`, `badblocks_set()`, `badblocks_clear()`, `ack_all_badblocks()`, `badblocks_show()`, `badblocks_store()`, `badblocks_init()`, `devm_init_badblocks()`, `badblocks_exit()`.

Dependencies/integration:
- Relies on `struct badblocks`, `struct badblocks_context`, and macros like `BB_OFFSET`, `BB_END`, `BB_LEN`, `BB_ACK`, `BB_MAKE`, `MAX_BADBLOCKS`, `set_changed()` from `<linux/badblocks.h>`.
- Uses seqlock for concurrent readers/writers: writes under `write_seqlock_irq*`, readers retry with `read_seqbegin/read_seqretry`.
- Sysfs helpers expose ranges as `"start length\n"` pairs and route writes back through `badblocks_set()`.

Risks:
- Complex in-place `memmove()` updates make off-by-one/count bugs the primary correctness hazard.
- `_badblocks_set()` may partially mutate state before returning failure if later insertion runs out of space; the comment explicitly says partial setting is treated as failure.
- `badblocks_show()` sets `bb->unacked_exist = 0` when showing unacked entries and finding none, but does so outside a write lock; that is a small state-maintenance subtlety worth reviewing.
- Shift-based rounding changes user-requested ranges before set/check/clear.

Study notes:
- The long header comment is effectively the algorithm spec; the code follows those numbered cases closely.
- The ack/unacked bit is semantically important: it changes overwrite permissions and `badblocks_check()` return value (`-1` for any unacknowledged overlap).
- `ack_all_badblocks()` both flips ack bits and opportunistically merges adjacent ranges afterwards.
