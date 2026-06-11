# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-13-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-13-invalid.s`
Negative tests for 4-lane widening byte multiply-accumulate forms like `smlall`. It attacks bad ZA target syntax, illegal slice widths/ranges, wrong `vgx` mode, width mismatches, bad lane indices, and illegal tuple relationships for both scalar-lane and tuple/tuple inputs. This file is primarily about enforcing the larger 4-lane accumulator addressing grammar.
