# Research: sources/binutils-gdb/gdb/features/nds32-fpu.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/nds32-fpu.xml`
NDS32 floating-point feature consisting of 32 64-bit double registers `fd0`-`fd31`. It groups them under `float` but exposes no FP status/control register. Study note: the absence of FPSCR-like state suggests this is intentionally a minimal visible subset or that control state lives elsewhere not shown here.
