# Research: sources/binutils-gdb/gdb/frame-id.h

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/frame-id.h`
- Purpose: defines the persistent identity object GDB uses to relocate frames across cache invalidations.
- Key symbols: `frame_id_stack_status`, `struct frame_id` fields (`stack_addr`, `code_addr`, `special_addr`, flags, `user_created_p`, `artificial_depth`), `to_string`, equality operators, `null_frame_id`, `outer_frame_id`, `is_sentinel_frame_id`.
- Dependencies: `CORE_ADDR`, string support, bitfield macros.
- Integration role: frame cache, unwinder cycle detection, selected-frame restoration, and artificial frame handling all depend on this structure’s semantics.
- Risks: equality intentionally treats missing code/special addresses as wildcards; this is powerful but can hide ambiguity if producers under-specify IDs.
- Study note: `FID_STACK_OUTER` and `FID_STACK_SENTINEL` are distinct states; outermost real/inlined frames are not represented as ordinary valid stack addresses.
