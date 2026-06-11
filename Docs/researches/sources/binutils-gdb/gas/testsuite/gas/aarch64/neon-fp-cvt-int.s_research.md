# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/neon-fp-cvt-int.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/neon-fp-cvt-int.s`
Large macro-generated AdvSIMD/AdvSISD conversion suite spanning FP<->int and FP<->fixed-point forms over `fbits=0..64`. The key symbols are `do_cvt` and `fcvts_with_fbits_wrapper`; the file is excellent for study, but deep macro expansion can obscure the exact failing variant.
