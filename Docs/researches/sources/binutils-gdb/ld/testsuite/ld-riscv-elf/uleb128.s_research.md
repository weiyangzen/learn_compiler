# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/uleb128.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/uleb128.s`
Purpose: tests that linker relaxation/compression does not corrupt `.uleb128` values derived from label differences. Important details: `.option rvc`, six repeated `call bar` sites between `.L0` and `.L1`, then two `.uleb128` encodings of label deltas. Integration role: label-distance metadata must stay correct even if instruction sizes change. Risk: this is fragile to code-size transformations and is specifically checking that post-link offsets are recomputed correctly.
