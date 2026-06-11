# Research: sources/bpf-next/kernel/kcsan/encoding.h

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kcsan/encoding.h`
- Purpose: compact encoding scheme for KCSAN watchpoints.
- Important symbols/configuration: `INVALID_WATCHPOINT`, `CONSUMED_WATCHPOINT`, `MAX_ENCODABLE_SIZE`, address/size/write bit layout, `encode_watchpoint()`, `decode_watchpoint()`, `watchpoint_slot()`, `matching_access()`, `check_encodable()`.
- Dependencies: compile-time constants from `kcsan.h`, `PAGE_SIZE`, bit helpers.
- Integration role: lets core runtime store a watchpoint as one atomic long and do lock-free matching.
- Risks: encoding drops upper address bits. The design accepts rare false positives and relies on report-time filtering to reject mismatched actual accesses.
- Study notes: slot placement is page-based, not object-based; adjacent-slot checking is the mechanism for handling accesses that straddle slot boundaries.
