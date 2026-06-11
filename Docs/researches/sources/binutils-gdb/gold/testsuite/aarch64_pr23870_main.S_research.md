# Research: sources/binutils-gdb/gold/testsuite/aarch64_pr23870_main.S

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/aarch64_pr23870_main.S`
AArch64 entry point `main` materializes the full absolute address of `bar` using `movz` plus chained `movk` relocations (`:abs_g3:` through `:abs_g0_nc:`), then calls `foo`. It integrates the C helpers above and is a focused regression for absolute-address relocation handling; study the four-slice address construction sequence.
