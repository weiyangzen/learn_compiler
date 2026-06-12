# Research: sources/gcc/gcc/c-family/c-pretty-print.h

## Purpose

`c-pretty-print.h` declares the shared C-family pretty-printer abstraction. It defines the core printer class, its extension points, helper macros, and the public helper routines used to render GCC trees as C-like or C++-like text.

## Important APIs and Data Structures

- `enum pp_c_pretty_print_flags`: small flag set controlling abstract declarator printing and GNU v3 formatting behavior.
- `class c_pretty_printer : public pretty_printer`: the main printer object. It stores `dump_flags`, `flags`, `offset_list`, and three function-pointer hooks:
  - `type_specifier_seq`
  - `ptr_operator`
  - `parameter_list`
- Virtual methods such as `constant`, `expression`, `statement`, `declaration`, `type_id`, `declarator`, and related grammar-level printers define the extension surface for front ends deriving from this base.
- Helper macros like `pp_type_specifier_seq`, `pp_ptr_operator`, `pp_parameter_list`, and `pp_c_maybe_whitespace` wrap common call patterns.
- Public helpers such as `pp_c_attributes_display`, `pp_c_expression_list`, `pp_c_type_cast`, `pp_c_string_literal`, and `print_c_tree`.

## Control Flow

- The header defines the interface, not the implementation.
- Typical flow is:
  1. construct a `c_pretty_printer`,
  2. optionally override hook function pointers or virtual methods in a derived class,
  3. invoke high-level methods like `expression`, `declaration`, or `statement`,
  4. rely on helper functions to emit syntax fragments with correct spacing and punctuation.
- `clone()` is part of the interface so callers working with `pretty_printer` polymorphically can duplicate printer instances.

## Dependencies

- Depends on GCC `tree` nodes, C-family common declarations from `c-common.h`, and the generic `pretty_printer` base class.
- Exposes `dump_flags_t`, `pp_flags`, and `vec<constructor_elt, va_gc>` in its public signatures, making it tightly coupled to GCC’s internal IR and pretty-printing infrastructure.

## Integration Points

- The C implementation in `c-pretty-print.cc` provides the default method bodies declared here.
- The C++ front end can derive from this class and override only the syntax differences while reusing the shared tree traversal.
- Diagnostic, dump, and debug code can call the free helper functions without owning a derived printer type directly.

## Risks

- The class is stateful: padding, flags, and hook function pointers must stay consistent for output to remain syntactically coherent.
- Because the extension mechanism is split between virtual methods and raw function pointers, partial overrides can easily create mixed C/C++ formatting behavior.
- Public signatures expose many internal GCC types, so the abstraction is not isolated from tree or dump representation changes.

## Test/Build Signals

- The header has no selftests itself.
- Its primary build signal is that derived printers and helper callers compile cleanly against the declared interface.
- Functional validation is driven by the implementation selftests in `c-pretty-print.cc` and by diagnostic/dump output elsewhere in the compiler.
