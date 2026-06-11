# Research: sources/binutils-gdb/gdb/nat/x86-linux.h

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/x86-linux.h`
Purpose: declarations for Linux x86 native helpers plus the `x86_linux_arch_size` value type. Important symbols: dirty-state accessors, thread lifecycle hooks, `x86_linux_ptrace_get_arch_size`, `x86_check_ssp_support`, and TLS descriptor helpers using `gdb::array_view<user_desc>`. Integration: shared header for Linux x86 nat pieces. Risk/study note: `x86_linux_arch_size` exposes only two booleans, so callers must interpret the `64-bit + x32` combination carefully.
