# Research: sources/binutils-gdb/gdb/arch/amd64.c

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/amd64.c`
- Purpose: builds AMD64/x32 target descriptions from xstate feature bits and environment toggles.
- Important symbols: `amd64_create_target_description`, optional features for AVX, AVX512, PKRU, CET shadow stack, Linux, and segment regs.
- Dependencies/integration: composes generated i386-family feature fragments; sets architecture string to `"i386:x86-64"` or `"i386:x64-32"` and Linux OSABI when requested.
- Risks: register numbering/order depends on exact feature inclusion sequence; callers must pass consistent `xstate_bv` semantics.
- Study notes: x32 is modeled as a variant target description here rather than separate architecture code.
