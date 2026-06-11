# Research: sources/binutils-gdb/gdb/features/rs6000/power-htm-fpu.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-fpu.xml`
Checkpointed FP state for HTM: `cf0`-`cf31` and `cfpscr`, all non-save-restore. It mirrors normal FPU state but as transaction checkpoints. Risk is that `cfpscr` is 64-bit `uint64`, so users comparing it with standard `fpscr` must account for width differences.
