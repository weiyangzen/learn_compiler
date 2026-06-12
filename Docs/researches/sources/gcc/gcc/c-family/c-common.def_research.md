# Research: sources/gcc/gcc/c-family/c-common.def

## Purpose

`c-common.def` is the declarative catalog of extra GCC tree codes that are shared by the C-family front ends beyond the generic codes in `tree.def`. The file does not contain executable logic; instead it feeds macro-based code generation through repeated `DEFTREECODE(...)` entries, which lets the compiler assign stable tree-code identifiers, names, code classes, and operand counts for C, C++, and Objective-C specific nodes.

## Important APIs/data structures

- `DEFTREECODE (CODE, "name", tree_code_class, operand_count)` is the only effective API in this file. The includer defines `DEFTREECODE` and consumes each row to build enums, metadata tables, or checking helpers.
- Notable tree codes declared here:
- `C_MAYBE_CONST_EXPR`: wrapper node used during C/ObjC parsing to preserve constant-expression state and pre-evaluation side effects such as VLA size computation.
- `EXCESS_PRECISION_EXPR`: records that semantic type and evaluation precision differ.
- `USERDEF_LITERAL`: C++ user-defined literal carrier with suffix, parsed value, and original numeric spelling.
- `COUNTOF_EXPR`, `MAXOF_EXPR`, `MINOF_EXPR`, `SIZEOF_EXPR`, `PAREN_SIZEOF_EXPR`: front-end specific expression nodes.
- `FOR_STMT`, `WHILE_STMT`, `DO_STMT`, `BREAK_STMT`, `CONTINUE_STMT`, `SWITCH_STMT`: statement nodes with fixed operand layouts later exposed through macros in `c-common.h`.
- `CONCEPT_DECL`: declaration node reused by the C++ front end and some common attribute handling.

## Control flow

There is no runtime control flow in this file. The effective flow is at compile time:

1. Another GCC source includes `c-common.def` after defining `DEFTREECODE`.
2. Each row expands into generated declarations or metadata for the requested pass.
3. Other code, especially `c-common.h` and dump/genericization logic, relies on the resulting tree-code enum values and operand counts.

## Dependencies

- Depends conceptually on GCC’s tree infrastructure, especially `tree.def` and `enum tree_code` generation conventions.
- Uses tree code classes such as `tcc_expression`, `tcc_statement`, `tcc_exceptional`, and `tcc_declaration`, which come from the core tree subsystem.
- Its comments explicitly tie `C_MAYBE_CONST_EXPR` cleanup to `c_fully_fold`, so consumers in `c-common.cc` must understand and eliminate temporary wrappers correctly.

## Integration points

- `c-common.h` publishes accessor macros like `C_MAYBE_CONST_EXPR_PRE`, `FOR_INIT_STMT`, `WHILE_COND`, and `SWITCH_STMT_BODY` that assume the operand ordering declared here.
- `c-dump.cc` switches on statement codes from this file to dump C-family tree nodes.
- Front-end parsers and folders create and later lower nodes such as `C_MAYBE_CONST_EXPR`, `EXCESS_PRECISION_EXPR`, and loop/switch statement nodes.
- Any change to operand counts or ordering here propagates into tree checking, genericization, diagnostics, and dumps across the C-family front ends.

## Risks

- Operand-order drift is the main maintenance hazard: the comments in this file must stay synchronized with accessor macros in `c-common.h` and with all creators/consumers of those nodes.
- These codes are shared by multiple front ends, so adding or changing a code can create cross-language regressions even if a change appears C-only.
- `C_MAYBE_CONST_EXPR` is explicitly temporary; if a consumer forgets to fold it away, later passes may see parse-time state wrappers they do not expect.
- Statement-node definitions encode front-end control structures in the tree layer; incorrect operand counts can become memory-layout bugs rather than ordinary semantic errors.

## Test/build signals

- This file has no standalone build target. Signals come indirectly from GCC bootstrap, tree-code generation, and any compile failures in files that include `c-common.def`.
- Parsing, folding, dumping, and C/C++ tests that exercise loops, switches, constant expressions, user-defined literals, `sizeof`-related warnings, or concepts are the strongest regression indicators for this file.
- Because the file is declarative, common failure modes are compile-time enum/table mismatches, tree-check assertion failures, or incorrect dumps rather than localized unit-test failures.
