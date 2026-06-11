# Research: sources/binutils-gdb/gdb/objc-lang.h

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/objc-lang.h`
Purpose: public header for Objective-C support entry points used by the parser and other GDB subsystems. Important symbols: class/selector lookup APIs, `find_objc_msgcall`, `find_imps`, message-list parser helpers, and `lookup_struct_noerr`. Dependencies/integration: bridges parser code (`parser_state`, `stoken`) with runtime/method-resolution code in `objc-lang.c`. Risks/study notes: interface is thin and exposes stateful parser helpers, so the real behavioral constraints live in the `.c` implementation.
