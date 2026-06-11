# Research: sources/elfutils/libdwfl/libdwflP.h

Source group: `group-004713-abaacb9cd237`
Grouped report: `Docs/researches/groups/group-004713-abaacb9cd237_research.md`

## `sources/elfutils/libdwfl/libdwflP.h`
- Purpose: internal libdwfl definitions, error catalog, core structs, helper prototypes, address-adjustment utilities, and non-public callback/data plumbing.
- Important symbols/config: `Dwfl_Error`, `DWFL_ERRORS`, internal structs `Dwfl`, `Dwfl_Module`, `Dwfl_Process`, `Dwfl_Thread`, `Dwfl_Frame`, `DEFAULT_DEBUGINFO_PATH`, many `INTDECL` exports.
- Dependencies: public `libdwfl.h`, `libebl.h`, internal libdw/libdwelf headers, search-tree utilities, optional debuginfod and ptrace/proc support.
- Integration role: the shared internal ABI for the whole `libdwfl` directory; almost every implementation file depends on these layouts and helper declarations.
- Risks/study notes: `Dwfl_Frame.regs_set` is fixed at three `uint64_t` words, so implicit max register-count assumptions matter; many invariants are documented only here; address-adjustment helpers are key to understanding main/debug/aux symbol bias handling.
