# Research: sources/bcc/src/cc/bcc_syms.cc

Source group: `group-000072-200bd83a6944`
Grouped report: `Docs/researches/groups/group-000072-200bd83a6944_research.md`

## `sources/bcc/src/cc/bcc_syms.cc`
- Purpose: implements BCC symbol resolution for kernel symbols (`KSyms`), per-process modules (`ProcSyms`), and build-id based lookup (`BuildSyms`), then exposes them through the C ABI in `extern "C"`.
- Important symbols/configuration: `ProcStat` tracks `/proc/<pid>/exe`, root, and mount namespace staleness; `ProcSyms::ModulePath` optionally resolves paths through a target process root namespace with `openat`; `ProcSyms::Module` classifies modules as `EXEC`, `SO`, `PERF_MAP`, `VDSO`, or `UNKNOWN`; default `bcc_symbol_option` enables debug-file use, CRC checking, lazy symbolization, and function/ifunc filtering.
- Dependencies/integration: relies on `bcc_procutils_each_module`, `bcc_procutils_each_ksym`, ELF helpers (`bcc_elf_*`), perf-map helpers, `abi::__cxa_demangle`, and `bcc_symbol` ABI from the header. `resolve_addr` uses module range data from `/proc/<pid>/maps`, and shared objects require `.text` metadata plus `__so_calc_mod_offset`.
- Risks: `readlink()` results in `ProcStat::refresh_root()` are not explicitly NUL-terminated before comparison/assignment, which is a correctness hazard; ownership is mixed (`sym->module` may be borrowed or heap-allocated depending on API path, `demangle_name` may need freeing); many failures degrade silently to partial symbol info; address lookup in nested symbols is subtle and easy to regress.
- Study notes: `find_addr()`’s backward walk is the key algorithm for nested symbol ranges; `resolve_addr()` prefers actual module ranges, then falls back to perf maps when ELF symbol lookup fails; `bcc_resolve_symname()` converts virtual/load addresses to file offsets for `ET_EXEC`/`ET_DYN`.
