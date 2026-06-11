# Research: sources/binutils-gdb/gdb/nat/x86-linux-tdesc.c

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/x86-linux-tdesc.c`
Purpose: build the correct Linux x86 target description for a thread by probing ptrace and XSAVE state. Important symbols: `x86_linux_tdesc_for_tid`; on `__x86_64__`, `x86_linux_ptrace_get_arch_size` selects 32-bit vs 64-bit vs x32; on i386, `have_ptrace_getfpxregs` probing provides fallback; `PTRACE_GETREGSET` on `NT_X86_XSTATE` populates cached `xstate_bv` and `xsave_layout`; `x86_check_ssp_support` may add `X86_XSTATE_CET_U`. Integration: feeds `amd64_linux_read_description` or `i386_linux_read_description`. Risks/study notes: cache storage is write-once by design; a 32-bit GDB/GDBserver refuses 64-bit inferiors; fallback when `GETREGSET` is unavailable uses conservative x87/SSE defaults.
