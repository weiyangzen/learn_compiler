# Research: sources/binutils-gdb/gold/testsuite/thumb_bl_out_of_range.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/thumb_bl_out_of_range.s`
- Purpose: Thumb `bl` targets just outside range so linker must emit stubs.
- Symbols/config: strategic `.align 8`, `.space`, mode switches between Thumb and ARM. Integration: used by disassembly-based stub-placement tests. Risk/study: stub table alignment is deliberate so addresses are predictable.
