# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-seg.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-seg.s`
Purpose: rejects illegal 64-bit segment-register moves involving memory with 32/64-bit sizes. Important items: `movq/movl` between `%ds` and memory in both directions. Integration role: segment-move operand-size validation. Risks/study notes: pairs with `x86-64-segment.s`, which exercises the legal subset.
