# Research: sources/binutils-gdb/gas/testsuite/gas/ft32/insnsc.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ft32/insnsc.s`
Purpose: dense FT32 instruction-selection/compression corpus with many specific register/immediate combinations, likely generated from encoding search results. Symbols/config: no labels beyond section start; repeated `add/sub/and/or/bins/ldi/sti/ldk/cmp/btst` patterns target particular encoding windows. Dependencies/integration: probes short-form selection, immediate range partitioning, and register-dependent encoding choices. Risks/study: readability is low by design; treat it as a golden operand matrix.
