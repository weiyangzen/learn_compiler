# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-prologue-skip-cf-protection-stackalign.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-prologue-skip-cf-protection-stackalign.c`
Purpose: compiler-generated-prologue testcase aimed at prologue skipping when control-flow protection and stack alignment interact. The body forces stack realignment via `alloca`, aligned local `a`, and a volatile store through `p`. Integration role is to let GDB decide where the executable body starts in a nontrivial prologue; risk is that compiler options materially affect the exact instruction pattern.
