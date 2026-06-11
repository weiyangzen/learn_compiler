# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl-2.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl-2.s`
Purpose: another `.arch` gating test, here for `vpconflictd` across `.avx`, `.avx512vl`, and `.avx512cd`. The file specifically contrasts invalid mixed-width use (`%ymm0` to `%zmm5`) with legal width-matched forms to verify feature and operand checks. Study note: this is more about rejection/acceptance by active ISA subset than about instruction syntax.
