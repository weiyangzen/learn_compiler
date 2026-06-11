# Research: sources/binutils-gdb/gdb/x86-linux-nat.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/x86-linux-nat.c`
- Purpose: GNU/Linux x86 nat backend covering fork/watchpoint state, target-description discovery, branch tracing, CET shadow-stack register access, and i386 TLS descriptor registers.
- Important symbols: `low_new_fork` copies debug-register mirrors across fork to match GDB core expectations despite kernel-version differences; `read_description` computes/caches xstate-enabled target descriptions; `enable_btrace`/`read_btrace`/friends wrap Linux branch-trace helpers; `x86_linux_fetch_ssp`/`store_ssp` use `PTRACE_[GS]ETREGSET` with `NT_X86_SHSTK`; `i386_fetch_tls_regs`/`store_tls_regs` move three TLS GDT entries through ptrace helpers.
- Dependencies/integration: built on `linux_nat_target`, `nat/x86-linux-dregs.h`, `nat/x86-linux-tdesc.h`, `nat/linux-btrace.h`, `gdb_proc_service`, and x86 shadow-stack helpers from `x86-tdep.c`.
- Risks: shadow-stack writes intentionally ignore `ENODEV`, so unavailable SSP can silently remain absent; TLS helpers assume exactly three TLS descriptors; description caching relies on stable xstate feature detection across calls.
- Study notes: this file is a good map of Linux-specific extensions that sit beside, not inside, the generic x86 debug-register layer.
