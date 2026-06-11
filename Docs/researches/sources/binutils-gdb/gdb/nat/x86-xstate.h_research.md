# Research: sources/binutils-gdb/gdb/nat/x86-xstate.h

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/x86-xstate.h`
Purpose: declaration header for x86 XSAVE queries. Important contracts: `x86_xsave_length` reports total XSAVE area size; `x86_fetch_xsave_layout` computes offsets only for features enabled in a supplied `xcr0` bitmap. Integration: lightweight interface between CPUID probing and tdesc generation. Risk/study note: callers must supply a trustworthy `xcr0`/length pair.
