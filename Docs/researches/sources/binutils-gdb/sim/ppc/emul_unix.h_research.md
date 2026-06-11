# Research: sources/binutils-gdb/sim/ppc/emul_unix.h

Source group: `group-000637-b75d8efcd23a`
Grouped report: `Docs/researches/groups/group-000637-b75d8efcd23a_research.md`

## `sources/binutils-gdb/sim/ppc/emul_unix.h`
- Purpose: declaration header for Unix-derived OS personalities supported here.
- Important symbols: `extern const os_emul emul_solaris;` and `extern const os_emul emul_linux;`.
- Dependencies: assumes `os_emul` is already defined.
- Integration role: exposes the two personalities to the rest of the simulator without leaking implementation details.
- Risks: none visible here.
- Study notes: use this as the index into `emul_unix.c`; there is no generic `emul_unix` export, only concrete Solaris/Linux personalities.
