# Research: sources/bcc/src/lua/bcc/sym.lua

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/lua/bcc/sym.lua`
- Purpose: Lua helpers for symbol-cache creation and module/symbol resolution.
- Important symbols: `create_cache(pid)` with `resolve(addr)` method; `check_path_symbol(module, symname, addr, pid, sym_off)`.
- Dependencies/config: uses FFI bindings to `bcc_symcache_*`, `bcc_resolve_symname`, and explicit freeing helpers.
- Integration role: supports uprobe attachment and user-facing address symbolization from Lua.
- Risks: manual memory management via `bcc_procutils_free`/`bcc_symbol_free_demangle_name` must stay paired with C ABI behavior. Errors are raised as Lua exceptions.
