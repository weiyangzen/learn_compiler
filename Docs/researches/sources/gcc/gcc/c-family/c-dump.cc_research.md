# Research: sources/gcc/gcc/c-family/c-dump.cc

## Purpose

`c-dump.cc` provides C-family specific tree-dumping support. It extends GCC’s generic tree dump machinery with awareness of C-family-only node attributes and statement layouts so developer-facing dumps can show meaningful fields for loops, switches, branch statements, and C bit-fields.

## Important APIs/data structures

- `static void dump_stmt (dump_info_p di, const_tree t)`: common helper that emits source line information when `EXPR_HAS_LOCATION (t)` is true.
- `bool c_dump_tree (void *dump_info, tree t)`: exported hook declared in `c-common.h` and called by generic dump infrastructure for C-family nodes.
- Consumed tree/layout APIs from `c-common.h`:
- `DECL_C_BIT_FIELD`
- `DO_BODY`, `DO_COND`
- `FOR_INIT_STMT`, `FOR_COND`, `FOR_EXPR`, `FOR_BODY`
- `SWITCH_STMT_COND`, `SWITCH_STMT_BODY`
- `WHILE_COND`, `WHILE_BODY`
- Generic dump APIs from `tree-dump.h`:
- `dump_int`
- `dump_string`
- `dump_child`

## Control flow

`c_dump_tree` is a simple dispatcher:

1. Cast the opaque dump context to `dump_info_p`.
2. Read `TREE_CODE (t)` to determine node kind.
3. For `FIELD_DECL`, emit `"bitfield"` when `DECL_C_BIT_FIELD (t)` is set.
4. For `BREAK_STMT` and `CONTINUE_STMT`, emit line metadata through `dump_stmt`.
5. For `DO_STMT`, `FOR_STMT`, `SWITCH_STMT`, and `WHILE_STMT`, emit line metadata and then dump selected child operands in a stable order.
6. Return `false`, allowing generic dumping logic to continue with default handling after the C-family-specific annotations.

## Dependencies

- Includes `c-common.h`, which supplies the front-end specific tree codes and accessor macros.
- Includes `tree-dump.h` for dump context type and helper routines.
- Depends on generic tree location support via `EXPR_HAS_LOCATION` and `EXPR_LINENO`.
- Relies on statement-node operand conventions established in `c-common.def` and exposed in `c-common.h`.

## Integration points

- Wired into GCC tree-dump infrastructure through the exported `c_dump_tree` hook.
- Serves developers and tests that inspect dumped trees for C, C++, and Objective-C front-end nodes.
- Indirectly validates the shape of C-family statement nodes: if operand mappings in `c-common.h` change, this dumper must change with them.

## Risks

- The implementation only dumps a subset of node attributes. New C-family tree codes or additional meaningful fields can be missed unless this file is updated.
- It assumes operand layouts are correct; if `FOR_STMT` or `SWITCH_STMT` definitions drift, dumps become misleading rather than obviously broken.
- Source-location reporting is conditional on `EXPR_HAS_LOCATION`; callers relying on line data may get sparse output if earlier passes strip or fail to set locations.
- Because the function returns `false`, it complements rather than replaces generic dumping; misunderstandings about that contract could cause duplicate or missing output if the surrounding dump framework changes.

## Test/build signals

- Tree-dump based regression tests are the clearest signal, especially those covering loop and switch statements or bit-field declarations.
- Compile-time failures are unlikely because the file is small, so the larger risk is silent dump-quality regressions visible only in expected-output diffs.
- Any changes to C-family statement node layouts in `c-common.def` / `c-common.h` should trigger corresponding dump output checks here.
