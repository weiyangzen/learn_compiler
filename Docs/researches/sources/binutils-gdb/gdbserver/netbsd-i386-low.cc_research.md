# Research: sources/binutils-gdb/gdbserver/netbsd-i386-low.cc

Source group: `group-000409-30d614488096`
Grouped report: `Docs/researches/groups/group-000409-30d614488096_research.md`

## `sources/binutils-gdb/gdbserver/netbsd-i386-low.cc`
- Purpose: NetBSD/i386 core-register mapping and target-description setup.
- Important symbols/configuration: local `netbsd_i386_gdb_regnum`; `netbsd_i386_fill_gregset`/`store_gregset`; tdesc built via `i386_create_target_description(X86_XSTATE_SSE_MASK, false, false)` and expedited with `i386_expedite_regs`.
- Dependencies: `netbsd-low.h`, `gdbsupport/x86-xstate.h`, `arch/i386.h`, `x86-tdesc.h`, `tdesc.h`.
- Integration role: i386-specific subclass for the generic NetBSD target framework.
- Risks: only `struct reg` GPR set is moved; x87/SSE and debug/TLS state are not handled in this file.
- Study notes: structurally identical to the amd64 NetBSD file; differences are register names and target-description constructor.
