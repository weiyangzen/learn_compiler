# Research: sources/binutils-gdb/sim/testsuite/h8300/ldc.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/ldc.s`
- Purpose/integration: status/control-register load coverage for `ccr`, `exr` (where present), and `sbr`/`vbr` on `h8sx`, using immediate, register, absolute, displacement, indirect, and postincrement memory sources.
- Important symbols/deps: `.data` fixtures `byte_pre`, `byte_src`, `byte_post`; branch-on-condition instructions immediately validate CCR effects after `ldc #... , ccr`; `stc` is used to read back `ccr/exr/sbr/vbr`.
- Risks/study notes: good file for privileged/control-register behavior and addressing-mode legality; comments note architectural differences (“Earlier versions, no exr”), and some postincrement assertions use byte-sized source data while pointer increments appear word-sized in checks, which is worth verifying against ISA rules.
