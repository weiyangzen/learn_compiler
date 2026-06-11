# Research: sources/binutils-gdb/gdb/python/py-frame.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-frame.c`
- Purpose: exposes stack frames as `gdb.Frame`, wrapping `frame_info_ptr` identity and offering inspection/navigation APIs.
- Important symbols: `frame_object` stores `frame_id`, `gdbarch`, and `frame_id_is_next` for corrupt-stack edge cases; `frame_object_to_frame_info` reconstructs a live frame; `frame_info_to_frame_object` builds Python wrappers; methods cover name/type/arch/PC/registers/blocks/function/navigation/SAL/variable lookup/selection/language/static link; `frapy_richcompare` only supports `==`/`!=`.
- Dependencies: core frame stack APIs, block/symbol/value APIs, charset/language helpers, and Python conversion helpers. `FRAPY_REQUIRE_VALID` centralizes invalid-frame checks.
- Integration role: foundational wrapper used by many other Python-facing subsystems, including finish breakpoints, frame filters, register-change events, and selected-frame helpers.
- Risks: frame objects are identity-based and can become invalid as execution changes; `frame_id_is_next` is a deliberate hack for corrupt stacks and is important when interpreting equality or liveness; variable lookup may depend on implicit block selection.
- Study notes: the invalid/corrupt-frame handling is the most non-obvious part; compare `frame_object_to_frame_info` with `frame_info_to_frame_object` to understand how Python frame handles survive partial stack corruption.
