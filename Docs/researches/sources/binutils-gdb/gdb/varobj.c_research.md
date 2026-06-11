# Research: sources/binutils-gdb/gdb/varobj.c

Source group: `group-000402-ecbd967ea8dc`
Grouped report: `Docs/researches/groups/group-000402-ecbd967ea8dc_research.md`

## `sources/binutils-gdb/gdb/varobj.c`
- Purpose: implements GDB/MI variable objects end to end: creation, lookup, child enumeration, updates, formatting, mutability, Python pretty-printer integration, lifetime management, and invalidation on objfile unload.
- Core state: `varobj_root` binds a root expression to language, arch, scope block, frame/thread identity, floating/global flags, and root lang callbacks; `varobj_dynamic` tracks Python visualizer state, child iterator, and the extra prefetched child used for `has_more`; globals `rootlist` and `varobj_table` are the live registries.
- Key flows: `varobj_create` parses/evaluates the expression in a selected/specified frame, caches type/value/lang ops, and optionally installs the object; `varobj_update` walks the tree, reevaluates root/children, detects value/type changes, updates dynamic children, and reports `varobj_update_result`; `install_new_value` is the central state transition for fetch/lazy handling, textual comparison, pretty-printer installation, and `not_fetched`/`updated` bookkeeping.
- Dependencies/integration: heavily coupled to expression parsing/evaluation (`parse_exp_1`, `value::evaluate`), frame/thread selection, language-specific `lang_varobj_ops`, value printing, observer hooks, and optional Python APIs (`gdbpy_*`, `py_varobj_get_iterator`). `INIT_GDB_FILE(varobj)` registers debug settings and an `free_objfile` observer for invalidation.
- Risks: root evaluation temporarily changes selected frame/thread; floating varobjs can replace the whole root object on type changes; update logic relies on textual value comparison, so printer changes affect change detection; dynamic-child support is intentionally partial for path expressions and tolerant of non-conforming pretty-printers by skipping them.
- Study notes: follow `varobj_create` -> `install_new_value` -> `varobj_list_children` -> `varobj_update`; mutation handling is split between RTTI-driven `update_type_if_necessary` and language hook `value_has_mutated`; objfile teardown safety is enforced by `varobj_invalidate_if_uses_objfile`.
