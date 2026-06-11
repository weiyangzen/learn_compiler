# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_26.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_26.s`
Purpose: macro-based special-case coverage for conversion and shift instructions after MOVPRFX. `test_cvt` checks that the prefix destination must match the wider architectural effect for `fcvt/fcvtzs/fcvtzu/scvtf/ucvtf`; `test_shift` checks strict destination-size matching for `lsl/lsr/asr` with vector shift operands. Integration role: captures instruction-family-specific MOVPRFX width rules.
