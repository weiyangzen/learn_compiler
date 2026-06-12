# Research: sources/gcc/gcc/cp/cxx-pretty-print.h

## Purpose

`cxx-pretty-print.h` declares the C++ frontend's pretty-printer interface. It defines the C++-specific printer class layered on top of the C-family printer, exposes the public formatting entry points used by diagnostics and helper code, and centralizes the lightweight macro wrappers that map C++ token operations onto the shared C pretty-printing primitives.

## Important APIs/Data Structures

- `enum cxx_pretty_printer_flags`: currently extends the base printer flag space with `pp_cxx_flag_default_argument`, reserving C++-specific formatting state without colliding with `c_pretty_printer` bits.
- `class cxx_pretty_printer : public c_pretty_printer`: public interface for C++-aware pretty printing.
- Virtual overrides on `cxx_pretty_printer`: `constant`, `id_expression`, `primary_expression`, `postfix_expression`, `unary_expression`, `multiplicative_expression`, `conditional_expression`, `assignment_expression`, `expression`, `type_id`, `statement`, `declaration`, `declaration_specifiers`, `simple_type_specifier`, `function_specifier`, `declarator`, `direct_declarator`, `abstract_declarator`, and `direct_abstract_declarator`.
- `std::unique_ptr<pretty_printer> clone() const override`: preserves polymorphic copy behavior for users holding the base printer type.
- `tree enclosing_scope`: mutable printer state used by the implementation to decide how much qualification to print.
- Exported helper declarations such as `pp_cxx_begin_template_argument_list`, `pp_cxx_colon_colon`, `pp_cxx_trait`, `pp_cxx_requires_expr`, `pp_cxx_constraint`, and the various requirement/constraint printers.
- Macro adapters like `pp_cxx_whitespace`, `pp_cxx_tree_identifier`, `pp_cxx_function_target_version`, and `pp_cxx_cv_qualifier_seq`: convenience aliases that keep C++ code readable while delegating to the shared C printer backend.

## Control Flow

As a header, this file defines the dispatch surface rather than executable control flow, but its structure shows the intended runtime layering. Consumers instantiate `cxx_pretty_printer`, then call base `pretty_printer` virtuals such as `expression`, `type_id`, `statement`, or `declaration`; dynamic dispatch routes those calls into the C++ overrides declared here and implemented in `cxx-pretty-print.cc`.

The macro layer is part of that flow. Most punctuation, whitespace, qualifier, and identifier rendering requests are deliberately mapped to `pp_c_*` helpers from the C-family printer, while C++-only behaviors are exposed as free functions. That split makes the implementation responsible only for grammar differences, not low-level token buffering.

The helper declarations also reveal a second dispatch tier used internally by diagnostics code: callers can request focused rendering of concepts, requires-clauses, `va_arg`, `offsetof`, constraints, or parameter mappings without manually driving the full expression/declaration printer.

## Dependencies

- Directly depends on `c-family/c-pretty-print.h` for the base printer class, token helper APIs, and inherited flag namespace.
- Uses GCC frontend `tree` types in method signatures, so it implicitly depends on the broader tree API supplied by the C++ frontend headers included by implementation units.
- Uses the standard library's `std::unique_ptr` through the base-class virtual interface.

## Integration Points

- Included by `cxx-pretty-print.cc`, which provides the concrete implementations of every declared method and helper.
- Used by C++ diagnostics and any frontend subsystem that needs a `pretty_printer` instance capable of understanding C++-specific tree nodes.
- The inheritance from `c_pretty_printer` means this header is also part of the C-family pretty-printing extension mechanism, not just a standalone C++ utility.
- The exported helper functions provide stable call points for other C++ frontend code that wants partial formatting without depending on the file-local static helpers in the `.cc` implementation.

## Risks

- The header is the ABI surface for the C++ pretty printer inside GCC. Adding, removing, or reordering virtual methods or state members can ripple into all callers that construct or subclass the printer.
- The macro alias layer hides the fact that many operations are still serviced by the C printer; mismatches between macro names and underlying semantics can make later maintenance errors subtle.
- `enclosing_scope` is public mutable state. Callers can set it incorrectly and produce misleading qualification in diagnostics without any type-level guardrail.

## Test/Build Signals

- The include guard and narrow dependency set make this file low risk for code generation, but high impact for compile integrity: mismatched declarations with `cxx-pretty-print.cc` would fail the build quickly.
- Because the header declares all major override points, any newly added expression/type/statement form in the implementation should be checked against this interface surface.
- Constraint and concepts helper declarations indicate diagnostics coverage should include builds where those symbols are referenced from outside the implementation unit, ensuring declarations stay in sync with use sites.
