# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/kill-during-detach.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/kill-during-detach.c`
Long-lived inferior with optional checkpoint-specific setup under global `with_checkpoint`. Important pieces are `dont_exit_just_yet`, compile-time `BINFILE`, optional file open/`fseek`, and the final spin loop before `_exit(0)`; integration role is stressing kill during detach, including restart/checkpoint state involving inferior syscalls. Risk is intentional blocking until GDB mutates globals.
