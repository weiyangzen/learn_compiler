# Research: sources/gcc/gcc/objcp/objcp-decl.cc

## Purpose
This file implements the Objective-C++ bridge routines declared in `objcp-decl.h`. Its job is to mimic the C front-end helper behavior closely enough that shared Objective-C support code can operate on top of the C++ front end.

## Important APIs/Data Structures
- `objcp_start_struct`: enters `extern "C"` context, creates or anonymizes a struct tag, cross-references it globally, and begins class definition.
- `objcp_finish_struct`: feeds fields one at a time through `finish_member_declaration`, finalizes the struct, checks duplicate ivars during Objective-C interface processing, and restores language context.
- `objcp_finish_function`: wraps C++ `finish_function` and forces RTL generation via `expand_or_defer_fn`.
- `objcp_xref_tag`: returns a global record tag lookup.
- `objcp_comptypes`: delegates to strict C++ type comparison.
- `objcp_begin_compound_stmt` / `objcp_end_compound_stmt`: adapt compound-statement creation and scope teardown to C++ semantics.

## Control Flow
Shared Objective-C runtime code calls the remapped helpers. `objcp_start_struct` pushes C language context first because metadata structs must behave like `extern "C"` declarations. `objcp_finish_struct` serializes member insertion to satisfy C++ field processing requirements, then finalizes and optionally checks ivar duplicates. Function finishing explicitly expands deferred C++ functions so Objective-C-generated helper code produces RTL like the C front end would. Compound statements are normalized through C++ scope-pop logic before being returned.

## Dependencies
- Includes `cp-tree.h` and depends heavily on C++ front-end entry points such as `push_lang_context`, `xref_tag`, `begin_class_definition`, `finish_member_declaration`, `finish_struct`, `expand_or_defer_fn`, `begin_compound_stmt`, and `do_poplevel`.
- Uses Objective-C helper `objc_detect_field_duplicates`.

## Integration Points
- Activated by `OBJCP_REMAP_FUNCTIONS` consumers in shared Objective-C support files.
- Critical for Objective-C++ metadata generation, struct template construction, and synthetic helper function emission.

## Risks
- The file intentionally approximates C helper behavior inside the C++ front end; subtle mismatches can surface only in ObjC++ mode.
- `objcp_finish_function` relies on the exact sequencing of C++ function finalization APIs, which are historically delicate.
- The per-field insertion loop in `objcp_finish_struct` is a workaround for C++ expectations; changes in C++ field processing could invalidate it.

## Test/Build Signals
- Strongest signal is successful compilation of ObjC++ sources that require runtime metadata or synthetic helper functions.
- ObjC++-specific regressions would include malformed metadata structs, missed duplicate-ivar diagnostics, or functions that parse but never reach RTL expansion.
- The file is small enough that compile failures are likely if upstream C++ APIs change.
