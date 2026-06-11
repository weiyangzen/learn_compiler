# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_misc.h

Source group: `group-003283-635b679413ef`
Grouped report: `Docs/researches/groups/group-003283-635b679413ef_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_misc.h`
Purpose: small utility header providing queue primitives, bitmap helpers, and a compile-time log2-roundup macro used by the Symbios driver.

Important symbols/configuration:
- Doubly-linked intrusive queue type `SYM_QUEHEAD` and helpers: `sym_que_init`, `sym_que_first/last`, `sym_insque_*`, `sym_remque_*`, `sym_que_splice`, `sym_que_move`, `sym_que_empty`.
- `sym_que_entry()` wraps `container_of`.
- Bit operations: `sym_set_bit`, `sym_clr_bit`, `sym_is_bit`.
- `_LGRU16_()` computes rounded-up base-2 log of a constant expression, used for table/hash sizing.

Dependencies:
- Requires `container_of`, `u32`, and standard kernel types/macros from included Linux headers elsewhere.
- `_LGRU16_()` is used in `sym_hipd.h` for `CCB_HASH_CODE`.

Integration role:
- Queue helpers underpin free/busy/completion queues in `sym_hcb`, plus optional per-LUN queues.
- `_LGRU16_()` supports script/hash layout calculations without runtime cost.

Risks:
- No internal locking; callers must provide synchronization.
- Queue helpers assume elements are correctly initialized and not doubly linked elsewhere.
- Bit helpers operate on `u32` arrays only.

Study notes:
- This is infrastructure, but it matters because many higher-level driver structures embed `SYM_QUEHEAD`.
- The splice/move helpers are useful for understanding how busy and completion queues may be batch-manipulated.
