# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16mm.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16mm.s`
Tiny positive test for `bfmmla` matrix multiply-accumulate on BF16 inputs. It checks only register-edge combinations, so its main role is mnemonic registration and operand-class validation for the BF16 matrix extension. Study note: because there is no negative companion here, failures would likely indicate missing instruction support rather than subtle range bugs.
