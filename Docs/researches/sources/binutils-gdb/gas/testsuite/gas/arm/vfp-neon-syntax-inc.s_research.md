# Research: sources/binutils-gdb/gas/testsuite/gas/arm/vfp-neon-syntax-inc.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp-neon-syntax-inc.s`
Shared macro-heavy corpus for VFP instructions written in NEON-style unified syntax, including conditional `vmov`, monadic/dyadic ops, zero-immediate compares, `vcvt/vcvtz`, fixed-point conversions with immediates, `vldm/vstm`, and `vldr/vstr`. It depends on `itblock.s` and mainly validates parser normalization plus conditional-form support across ARM/Thumb wrappers.
