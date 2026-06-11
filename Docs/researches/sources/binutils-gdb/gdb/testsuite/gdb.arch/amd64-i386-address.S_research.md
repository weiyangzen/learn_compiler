# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-i386-address.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-i386-address.S`
Tiny 32-bit style assembly stub that pushes `0xdeadf00d`, copies `%esp` to `%ebx`, and traps with `int3`. Purpose is to expose i386-address semantics under an amd64 test harness, likely around stack/address display. Important symbols are `_start` and the immediate constants/register setup. No CFI or libc dependencies; the integration value is exact control of register/stack state at the trap. Risk is architecture-mode sensitivity because it relies on 32-bit registers and a raw entrypoint.
