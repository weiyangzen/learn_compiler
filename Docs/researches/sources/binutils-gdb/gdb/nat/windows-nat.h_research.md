# Research: sources/binutils-gdb/gdb/nat/windows-nat.h

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/windows-nat.h`
Purpose: interface and state definitions for the Windows native layer. Important symbols/configuration: `windows_thread_info` tracks suspend state, pending stops, last event/signal, context union, thread-local base, optional Cygwin signal links, and name cache; `windows_process_info` declares virtual hooks the embedding target must implement; dynamic-function-pointer macros/types rename optional WinAPI entry points; `WindowsContext` and overloaded helpers abstract `CONTEXT` vs `WOW64_CONTEXT`. Integration: defines the contract between generic Windows nat code and target-specific higher layers. Risks/study notes: state machine complexity is high, especially around `DBG_REPLY_LATER`, deferred events, and mixed native/WOW64 context handling.
