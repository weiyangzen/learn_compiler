# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fp_comp2.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fp_comp2.s`
PA 2.0 floating compute supplement covering `fmpyfadd/fmpynfadd` and sign-manipulation ops `fneg/fnegabs`, especially with LR half-register names. `.LEVEL 2.0` and `%frXR/%frYL` syntax are critical here; the file’s role is to catch PA2 and LR-register parser issues missed by the baseline FP compute tests.
