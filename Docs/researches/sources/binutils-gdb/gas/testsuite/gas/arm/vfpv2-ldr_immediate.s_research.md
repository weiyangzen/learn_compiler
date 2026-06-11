# Research: sources/binutils-gdb/gas/testsuite/gas/arm/vfpv2-ldr_immediate.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfpv2-ldr_immediate.s`
ARM unified-syntax literal-load test for VFPv2 where `vldr =imm` must stay literal because VFPv2 lacks the relevant `vmov` immediate forms. `.align` and `.pool` are the important controls; study that both `d` and `s` constants are intentionally non-convertible here.
