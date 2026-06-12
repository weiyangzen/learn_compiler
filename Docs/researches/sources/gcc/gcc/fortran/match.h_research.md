# Research: sources/gcc/gcc/fortran/match.h

## Purpose
`match.h` is the public matcher interface for the GNU Fortran front end. It exposes parser-global state used during matching and declares the statement, declaration, directive, array, I/O, and expression matcher entry points implemented across the Fortran front-end sources.

## Important APIs and Data Structures
- Exported globals:
  `gfc_new_block`, `gfc_statement_label`, `gfc_matching_ptr_assignment`, `gfc_matching_procptr_assignment`, `gfc_matching_prefix`, and `gfc_typebound_default_access`.
- Generic matcher primitives:
  `gfc_match`, `gfc_match_char`, `gfc_match_name`, `gfc_match_symbol`, `gfc_match_intrinsic_op`, `gfc_match_iterator`, `gfc_match_parens`, `gfc_match_type_spec`, and `gfc_match_member_sep`.
- Statement-level parser entry points:
  declarations for program/control-flow matchers, allocation and call statements, OpenACC/OpenMP directives, declarations and attributes, interfaces, I/O, module/use statements, and expression parsing.
- Shared parser-side structures appear in signatures throughout:
  `gfc_symbol`, `gfc_symtree`, `gfc_expr`, `gfc_iterator`, `gfc_typespec`, `gfc_array_spec`, `gfc_array_ref`, `gfc_actual_arglist`, `gfc_statement`, `gfc_intrinsic_op`, and `gfc_common_head`.

## Control Flow
- The header itself has no executable control flow; its role is to define the call graph boundaries between parser subsystems.
- The declarations reveal the intended layering:
  generic token matchers at the top, then statement matchers, then subsystem-specific entry points from `decl.cc`, `primary.cc`, `matchexp.cc`, `interface.cc`, `io.cc`, and module handling.
- The exposed globals also indicate that matching is stateful rather than purely functional, especially for block creation, statement labels, and pointer-assignment context.

## Dependencies
- `match.h` depends on core front-end type definitions from headers pulled in before it, especially `gfortran.h`.
- It is tightly coupled to implementations spread across multiple Fortran front-end translation units:
  `match.cc`, `matchexp.cc`, `decl.cc`, `primary.cc`, `array.cc`, `interface.cc`, `io.cc`, `module.cc`, OpenMP/OpenACC sources, and related parser components.
- Default arguments in several declarations show it is compiled as C++ within the GCC front end.

## Integration Points
- Any parser component that needs to invoke matching logic includes this header.
- The file centralizes the cross-module contract for how statement parsing is entered and how shared parser state is referenced.
- `matchexp.cc` and `match.cc` are directly connected through the declarations here: statement matchers can request `%e` expression parsing, while expression parsing can call generic token matchers declared in the same header.
- External consumers also rely on the stability of these signatures for parser orchestration and semantic analysis handoff.

## Risks
- Because this header is a broad interface surface, signature changes can cause widespread compile failures or subtler ABI-like mismatches between parser modules.
- The header exposes mutable globals, which increases coupling and makes parser behavior sensitive to call ordering.
- Adding new matchers here without preserving grouping or ownership can make the parser interface harder to navigate and easier to misuse.
- Default arguments and overloaded-looking entry points must remain consistent with implementations, or the parser will fail to compile cleanly.

## Test/Build Signals
- The strongest build signal is whether the Fortran front end still compiles after any signature or declaration change.
- Regression coverage is indirect:
  parser tests for statements, directives, declarations, and expressions validate that callers still reach the correct matcher implementations through this interface.
- Header-level mistakes tend to surface quickly as compile-time errors, while state-global misuse usually requires parser test coverage to detect.
