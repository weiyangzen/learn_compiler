# Research: sources/binutils-gdb/gdb/nat/x86-linux-tdesc.h

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/x86-linux-tdesc.h`
Purpose: declaration and lifetime contract for Linux x86 tdesc selection. Important contract: caller-owned `xstate_bv_storage` and `xsave_layout_storage` must persist until process termination because the function caches into them once. Integration: small but important boundary between native probing and arch description code. Risk/study note: callers must pass stable storage, not temporaries.
