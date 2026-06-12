# Research: sources/gcc/gcc/cp/cxx-pretty-print.cc

## Purpose

`cxx-pretty-print.cc` implements the C++ frontend's tree-to-source pretty printer. It turns GCC C++ tree nodes back into readable C++ syntax for diagnostics, dumps, and user-facing messages, covering expressions, declarations, statements, types, templates, concepts, constraints, and modern C++ constructs that the generic C printer does not understand.

## Important APIs/Data Structures

- `cxx_pretty_printer` method overrides: `constant`, `id_expression`, `primary_expression`, `postfix_expression`, `unary_expression`, `multiplicative_expression`, `conditional_expression`, `assignment_expression`, `expression`, `type_id`, `statement`, `declaration`, `declaration_specifiers`, `simple_type_specifier`, `function_specifier`, `declarator`, `direct_declarator`, `abstract_declarator`, and `direct_abstract_declarator`.
- Name-formatting helpers: `pp_cxx_unqualified_id`, `pp_cxx_nested_name_specifier`, `pp_cxx_qualified_id`, `pp_cxx_template_id`, and `pp_cxx_conversion_function_id`.
- Type/declarator helpers: `pp_cxx_type_specifier_seq`, `pp_cxx_ptr_operator`, `pp_cxx_parameter_declaration_clause`, and `pp_cxx_exception_specification`.
- Statement/declaration helpers: `pp_cxx_ctor_initializer`, `pp_cxx_function_definition`, `pp_cxx_template_declaration`, namespace-definition helpers, and explicit specialization/instantiation printers.
- C++20-and-later helpers: `pp_cxx_requires_expr`, requirement printers, fold-expression printers, `pp_cxx_trait`, `pp_cxx_constraint`, and `pp_cxx_concept_definition`.
- `cxx_pretty_printer::enclosing_scope`: state used to suppress redundant qualification and print dependent/member names correctly.

## Control Flow

The class is built around recursive dispatch by `TREE_CODE`. At the bottom, small token helpers such as `pp_cxx_colon_colon`, `pp_cxx_begin_template_argument_list`, `pp_cxx_end_template_argument_list`, and `pp_cxx_separate_with` manage spacing and punctuation. `pp_cxx_nonconsecutive_character` specifically prevents problematic token merging for adjacent `<` or `>` characters.

Name printing forms one major layer. `pp_cxx_unqualified_id` handles identifiers, declarations, destructors, template parameters, template-ids, baselinks, and record/enum names. `pp_cxx_nested_name_specifier` walks containing scopes recursively, inserts `template` where dependent lookup requires it, and emits `::` separators. `pp_cxx_qualified_id` combines those pieces for declarations, pointer-to-member constants, scope refs, and dependent names.

Expression printing is split by grammar tier. `expression` is the main dispatcher and forwards to `primary_expression`, `postfix_expression`, `unary_expression`, `multiplicative_expression`, `conditional_expression`, `assignment_expression`, or specialized helpers for new/delete, pointer-to-member expressions, fold expressions, traits, and constraints. Call printing in `postfix_expression` is notable because it reconstructs member-call syntax from GCC's lowered call representation by detecting object-member functions, printing the object expression followed by `.` or `->`, and then skipping the implicit first argument in the argument list.

Type and declarator printing forms another pipeline. `type_id` and `simple_type_specifier` decide whether a tree is a plain type-specifier, an array/function/declarator form, `decltype`, `typename`, constrained placeholder, `std::nullptr_t`, reflection type, or trait form. `direct_declarator`, `declarator`, `abstract_declarator`, and `direct_abstract_declarator` rebuild pointer/reference/member-pointer syntax, parameter lists, cv-qualifiers, exception specifications, and trailing requires-clauses.

Statement and declaration printing dispatch similarly by tree code. `statement` handles constructors, using declarations, try/catch, conditionals, loops, EH cleanup, and some OpenMP-specific statement forms. `declaration` prints static assertions, template declarations, ordinary declarations, namespace constructs, functions, and concept definitions, with helper layers for template parameter lists and explicit specialization/instantiation syntax.

The final section adds support for modern constraint syntax. `pp_cxx_requires_clause`, `pp_cxx_requires_expr`, requirement printers, `pp_cxx_parameter_mapping`, and `pp_cxx_constraint` recursively render atomic, conjunctive, and disjunctive constraints, ensuring concepts diagnostics can show source-like forms instead of raw internal trees. The constructor wires the C++-specific type-specifier and parameter-list printers into the inherited `c_pretty_printer` callback slots, and `clone` preserves polymorphic copying behavior.

## Dependencies

- Depends on `cp-tree.h` for all C++ tree codes, template/concept metadata, declaration predicates, and scope queries.
- Builds on `cxx-pretty-print.h` for the class definition and exported helper declarations.
- Uses `tree-pretty-print.h` plus the inherited `c_pretty_printer` facilities for generic token emission, fallback printing, and shared C-family grammar layers.

## Integration Points

- Serves diagnostics and dumps anywhere the C++ frontend needs source-like rendering of trees.
- Extends the generic C-family pretty printer rather than replacing it, so unsupported or shared constructs fall back to base-class behavior.
- Exposes free helper functions declared in the header for concepts, traits, `offsetof`, `va_arg`, and related syntax, allowing other diagnostic code to request narrowly scoped formatting.
- The constructor's assignment of `type_specifier_seq` and `parameter_list` callback slots means base printing code can transparently call back into C++-specific logic.

## Risks

- The file mirrors C++ grammar across thousands of lines and many tree codes. New language features or new frontend tree shapes must be threaded through multiple dispatch layers or diagnostics degrade to unsupported-tree output.
- Pretty-printing member calls is sensitive to the exact internal lowering of implicit object arguments; changes in call representation can produce misleading reconstructed syntax.
- Scope suppression depends on `enclosing_scope`. If callers do not set that state correctly, diagnostics can become under-qualified or over-qualified in dependent/template contexts.
- Constraint and fold-expression support is syntax-sensitive; spacing or punctuation mistakes can turn a readable diagnostic into invalid or ambiguous pseudo-source.

## Test/Build Signals

- The file explicitly covers modern language features including concepts, requires-expressions, fold expressions, reflection-related nodes, user-defined literals, and constrained placeholders; diagnostic tests for those constructs are direct coverage signals.
- Because many paths reconstruct source from lowered trees, regression tests should compare emitted diagnostics for member calls, template-ids, destructor syntax, and exception specifications.
- The presence of fallback calls to `c_pretty_printer` means mixed C/C++ syntax coverage matters, especially where tree ownership between the generic and C++ printers changes.
- Token-merging guards around template delimiters indicate tests for nested template argument lists and `>>`/`<<` adjacency are important formatting checks.
