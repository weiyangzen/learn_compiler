# Research: sources/gcc/gcc/fortran/gfortran.h

## Purpose

`gfortran.h` is the central declaration header for the GNU Fortran front end.  It establishes the common constants, enums, tree-shaped data structures, global state declarations, allocation macros, and cross-file function prototypes used by scanner, parser, resolver, intrinsic handling, OpenMP/OpenACC handling, semantic checks, and translation.

The file is intentionally broad: it documents that the front end keeps most shared declarations in one header to avoid ordering problems among many smaller headers.  It also enforces include ordering by requiring `coretypes.h` first and by setting `GCC_DIAG_STYLE` before `diagnostic-core.h` so Fortran-specific diagnostics can use the custom `__gcc_gfc__` format checking style.

## Important APIs and Data Structures

Major constants and macros include `GFC_MAX_SYMBOL_LEN`, `GFC_LETTERS`, `MAX_SUBRECORD_LENGTH`, `PREFIX`, `GFC_PREFIX`, `BLANK_COMMON_NAME`, CFI descriptor constants for ISO Fortran binding compatibility, structural helper macros such as `gfc_bt_struct`, and allocation helpers such as `gfc_get_array_spec`, `gfc_get_component`, `gfc_get_actual_arglist`, `gfc_get_omp_clauses`, `gfc_get_code`, and related `XCNEW` wrappers.

The front-end enum surface is large and acts as a shared vocabulary.  Important groups include statement matching (`gfc_statement`), executable IR operations (`gfc_exec_op`), expression kinds (`expr_t`), array and reference shapes (`array_type`, `ar_type`, `gfc_array_ref_dimen_type`), symbol classification (`sym_flavor`, `procedure_type`, `sym_intent`, `gfc_access`, `ifsrc`, `save_state`), intrinsic operators (`gfc_intrinsic_op`), arithmetic status (`arith`), and OpenMP/OpenACC clause-specific enums.

Core semantic structures are:

- `symbol_attribute`, a dense bitfield record for every attribute that can attach to a symbol, including storage, procedure, access, interoperability, class, PDT, OpenMP, OpenACC, and extension attributes.
- `gfc_typespec`, the type descriptor for expressions, symbols, components, and dummy arguments.  It stores basic type, kind, derived-type/character-length payload, procedure interface symbol, interoperability flags, deferred status, and PDT kind metadata.
- `gfc_array_spec`, `gfc_array_ref`, and `gfc_ref`, which describe declared array bounds and expression-level references through arrays, components, substrings, and inquiries.
- `gfc_symbol`, the primary entity node.  It combines the name/module identity, declaration location, type, attributes, interfaces, arguments, result symbol, derived-type components, namespace ownership, common-block links, module/intrinsic origin, backend declaration, association state, and memory reference count.
- `gfc_namespace`, the scope container.  It owns symbol trees, user-operator trees, common-block trees, OpenMP UDR/mapper trees, type-bound procedure trees, default implicit typing, executable code, child namespaces, use statements, OpenMP/OpenACC declaration lists, char-length lists, alternate entries, import state, and resolution/translation flags.
- `gfc_expr`, the expression node.  It records expression kind, type, rank/corank/shape, symbol/ref chains, source locus, error/finalization/resolution flags, literal representations, operator/function/component-call payloads, constructors, and PDT parameter lists.
- `gfc_code`, the executable statement IR node.  It stores the operation code, nested block and sibling links, labels, expressions, resolved call targets, and operation-specific payloads for calls, loops, I/O, allocation, blocks, OpenMP/OpenACC clauses, synchronization, and concurrent locality.

Other important structures include `gfc_component`, `gfc_formal_arglist`, `gfc_actual_arglist`, `gfc_intrinsic_sym`, `gfc_intrinsic_arg`, `gfc_check_f`, `gfc_simplify_f`, `gfc_resolve_f`, `gfc_st_label`, `gfc_interface`, `gfc_typebound_proc`, `gfc_common_head`, `gfc_symtree`, `gfc_gsymbol`, `gfc_omp_clauses`, `gfc_omp_namelist`, `gfc_omp_udr`, `gfc_omp_udm`, `gfc_dt`, and `gfc_option_t`.

The prototype section exposes front-end subsystems by source file role: scanner lifecycle and character reading, misc formatting/type helpers, option initialization, diagnostics, arithmetic and kind validation, symbol and namespace management, intrinsic lookup/conversion, OpenMP/OpenACC resolution and freeing, expression creation/checking/copying/freeing, statement IR creation/freeing, semantic resolution, coarray rewriting, array constructor/shape handling, interface comparison and extension, I/O resolution, module handling, primary-expression parsing, code generation, parse-tree dumping, dependency checks, class helpers, front-end passes, simplification helpers, and translation hooks.

## Control Flow

This header does not implement the compiler pipeline, but it defines the data contracts that let the pipeline move through phases.  A typical flow implied by the declarations is: scanner state (`gfc_file`, `gfc_linebuf`, `locus`, scanner prototypes) feeds parser/matcher functions, which allocate and fill symbols, namespaces, expressions, references, labels, and `gfc_code` nodes.  Resolver functions then walk `gfc_namespace`, `gfc_symbol`, `gfc_expr`, and `gfc_code` graphs to check typing, interfaces, OpenMP/OpenACC clauses, array ranks, coarray rules, and intrinsic calls.  Translation functions consume the resolved namespace and code tree to generate backend declarations and code.

Ownership and lifecycle are part of the control model.  Namespace-level lists own many subordinate structures; symbols use explicit reference counting because some symbols are reachable from more than one namespace.  The undo/checkpoint API around symbols allows tentative parser changes to be committed or restored.  Numerous `gfc_free_*` declarations identify which structures need dedicated release logic rather than shallow freeing.

The header also encodes cross-phase flags.  Examples include `symbol_attribute.referenced`, `gfc_symbol.resolve_symbol_called`, `gfc_namespace.resolved`, `gfc_namespace.types_resolved`, `gfc_namespace.translated`, `gfc_expr.do_not_resolve_again`, and OpenMP/OpenACC directive state bits.  These flags are essential guardrails against duplicate diagnostics, duplicate resolution, and invalid later mutation of already-used entities.

## Dependencies

The header depends directly on `libgfortran.h`, `intl.h`, `splay-tree.h`, `omp-selectors.h`, `mpfr.h`, `mpc.h`, and `diagnostics/buffering.h`.  It also assumes earlier GCC core declarations from `coretypes.h` and uses GCC infrastructure types and macros such as `tree`, `location_t`, `HOST_WIDE_INT`, `ENUM_BITFIELD`, `XCNEW`, `XRESIZEVEC`, `ATTRIBUTE_*`, `hash_map`, `nofree_string_hash`, and diagnostic formatting support.

The CFI constants must remain synchronized with the runtime-facing ISO Fortran binding definitions.  The many prototypes depend on implementation files named in comments, but this report only infers those relationships from declarations inside this header.

## Integration Points

`gfortran.h` is the primary integration surface among the Fortran front-end modules.  Parser/matcher code shares `match`, `gfc_statement`, `gfc_code`, `gfc_expr`, `gfc_namespace`, and `gfc_symbol`; symbol handling shares `symbol_attribute`, `gfc_symtree`, and namespace/global symbol APIs; intrinsic handling shares `gfc_intrinsic_sym` and intrinsic IDs; OpenMP/OpenACC handling shares clause and directive data structures; I/O handling shares statement-specific structures; translation shares backend `tree` fields stored on symbols, components, labels, namespaces, expressions, and code nodes.

It also integrates with the GCC diagnostic layer through `GCC_DIAG_STYLE`, `ATTRIBUTE_GCC_GFC`, `gfc_error`, `gfc_warning`, buffering APIs, and source `locus` conversion helpers.  It integrates with the driver and options layer through `gfc_option_t`, `gfc_init_options`, `gfc_handle_option`, and `gfc_post_options`.  It integrates with runtime ABI and module files through symbol attributes, C interoperability flags, ISO module symbol IDs, CFI constants, and backend declarations.

## Risks

The largest risk is coupling: a change to a central struct layout, enum value, bitfield width, or macro can affect parsing, module serialization, resolution, diagnostics, and code generation.  Comments explicitly warn about synchronized definitions, such as CFI constants and `gfc_namespace` OpenMP bitfield sizing.

Enum ordering is a compatibility risk.  `GFC_INTRINSIC_OPS` assumes the numbering of intrinsic operators, and statement/executable enums are used across parsing and lowering.  Adding OpenMP/OpenACC statements or clauses without updating all match, resolve, free, and translation paths can silently produce incomplete handling.

Memory ownership is subtle.  Symbols are partly reference-counted, but many pointers are intentionally weak because namespace lifetime protects them.  Introducing new strong references without updating free/release paths risks leaks or use-after-free.  Likewise, new fields in clause, expression, or code structures usually require updates in copy, free, resolver, and traversal helpers.

Bitfield density is another risk.  `symbol_attribute` and OpenMP clause structures are packed with semantic flags; adding flags can change ABI-like internal assumptions, module-file behavior, or diagnostic paths.  The header also contains include-order checks, so moving it or including diagnostics first can break format checking.

## Test and Build Signals

Build signals are primarily compile-time: include-order errors in this header are deliberate, missing declarations surface across most Fortran front-end translation units, and mismatched struct/enum updates usually fail in parser, resolver, OpenMP/OpenACC, intrinsic, or translation builds.

Runtime/compiler test signals should include Fortran parsing and resolution tests that exercise symbols, implicit typing, derived types, procedure interfaces, PDTs, class/polymorphic handling, array references, I/O statements, coarrays, module use, intrinsic resolution, and OpenMP/OpenACC directives.  Because this header is a shared contract rather than executable logic, meaningful validation comes from rebuilding the Fortran front end and running the Fortran testsuite subsets affected by any changed declaration.
