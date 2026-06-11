# Research: sources/binutils-gdb/gdb/nat/x86-xstate.c

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/x86-xstate.c`
Purpose: host-side CPUID helpers for XSAVE size/layout discovery. Important symbols: internal `xsave_feature_offset`, exported `x86_xsave_length`, and `x86_fetch_xsave_layout`, which fills offsets for AVX, opmask, high-ZMM, full-ZMM, and PKRU regions from CPUID leaf `0xD`. Integration: used by Linux x86 tdesc code to cache XSAVE layout metadata. Risks/study notes: this reflects host CPUID capabilities, so it is valid only when host CPUID matches the environment GDB is reasoning about; missing CPUID support collapses sizes/offsets to zero.
