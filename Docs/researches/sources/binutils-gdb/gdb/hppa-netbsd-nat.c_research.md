# Research: sources/binutils-gdb/gdb/hppa-netbsd-nat.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/hppa-netbsd-nat.c`
- Purpose: native NetBSD/HPPA ptrace backend for fetching/storing GPR/FPR state.
- Important symbols: `hppa_nbsd_nat_target`; `hppanbsd_supply_gregset`/`collect_gregset`; `hppanbsd_supply_fpregset`/`collect_fpregset`; the `*_supplies_p` predicates gate which ptrace call is needed.
- ABI/configuration: register layout is hard-coded to `struct reg`/`struct fpreg` ordering from `<machine/reg.h>`; LWP-aware ptrace is used via `regcache->ptid().lwp()`.
- Dependencies/integration: depends on NetBSD ptrace request set (`PT_GETREGS`, `PT_SETREGS`, `PT_GETFPREGS`, `PT_SETFPREGS`) and HPPA register numbering from `hppa-tdep.h`.
- Risks: layout assumptions are fixed offsets into native structs, so kernel ABI drift would require code updates; only the register subsets represented by `struct reg`/`struct fpreg` are handled.
- Study notes: this file is runtime/native transport only; signal trampolines and core files are handled separately in `hppa-netbsd-tdep.c`.
