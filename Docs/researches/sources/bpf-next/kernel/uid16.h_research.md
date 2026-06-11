# Research: sources/bpf-next/kernel/uid16.h

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/uid16.h`
- Purpose: internal prototypes for modern `__sys_*` credential setters used by the 16-bit compatibility wrappers.
- Important symbols: declarations for `__sys_setuid`, `__sys_setgid`, `__sys_setreuid`, `__sys_setregid`, `__sys_setresuid`, `__sys_setresgid`, `__sys_setfsuid`, `__sys_setfsgid`.
- Dependencies/config: header is minimal and purely internal.
- Integration role: decouples `uid16.c` from direct syscall-definition internals while keeping the wrappers thin.
- Risks: prototype drift would silently break compatibility wrappers.
- Study notes: this file matters only as an ABI bridge header.
