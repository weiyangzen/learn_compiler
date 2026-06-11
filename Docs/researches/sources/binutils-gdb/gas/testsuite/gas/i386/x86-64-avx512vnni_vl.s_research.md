# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vnni_vl.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vnni_vl.s`
Purpose: same VNNI family for `AVX512{VNNI,VL}` xmm/ymm widths. Important items are width-specific broadcast scaling (`{1to4}`/`{1to8}`), masks, disp8 boundaries, and both syntax modes. Integration role is checking that VL variants share mnemonic legality but use different tuple sizing; risk/study note: matrix coverage is broad and repetitive, so it is mainly a regression net for encoder tables.
