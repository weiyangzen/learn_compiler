# Research: sources/binutils-gdb/gdb/features/loongarch/lbt.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/loongarch/lbt.xml`
Minimal schema for the LoongArch LBT extension: `scr0`-`scr3`, `eflags`, and `ftop`. It exists as a separate optional feature, keeping translation/emulation state isolated from the base register file. Study note: the reuse of x86-flavored names like `eflags`/`ftop` is notable and implies compatibility machinery; misinterpreting them as native LoongArch core state would be a debugger-modeling mistake.
