# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/reloc-mlx.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/reloc-mlx.s`
Purpose: targeted test for relocation handling inside an `.mlx` bundle with `brl.call.sptk.many`. Dependencies/integration: checks that long-branch/call relocation generation still works under explicit template selection. Risks/study notes: tiny but high leverage because MLX bundling is unusual and relocation-sensitive.
