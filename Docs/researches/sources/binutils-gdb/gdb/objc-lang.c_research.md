# Research: sources/binutils-gdb/gdb/objc-lang.c

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/objc-lang.c`
Purpose: implements GDB’s Objective-C language layer: symbol demangling, parser helpers for message sends, `NSString` literal evaluation, `info selectors/classes`, `print-object`, and runtime-assisted stepping through `objc_msgSend*`. Important symbols: `objc_language`, `lookup_objc_class`, `lookup_child_selector`, `find_imps`, `find_objc_msgcall`, `methcalls[]`, parser state globals `msglist_len/selname_chain/msglist_sel`, and the `expr::objc_nsstring_operation` / `expr::objc_msgcall_operation` integration points. Dependencies/integration: heavy use of inferior calls (`call_function_by_hand`, `find_function_in_inferior`), minimal symbols, parser state, `language_defn`, frame/gdbarch hooks, and per-`objfile` registry data (`objc_objfile_data`) to cache whether an objfile contains ObjC methods. Risks/study notes: runtime layout readers (`read_objc_*`) use fixed 4-byte field sizes/offsets and appear tied to older ObjC ABIs; parser helpers mutate global state and are not reentrant; class/selector discovery depends on inferior execution and specific runtime symbol names.
