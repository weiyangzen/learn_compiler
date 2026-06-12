# Research: sources/gcc/gcc/objc/objc-next-runtime-abi-01.cc

## Purpose
`objc-next-runtime-abi-01.cc` implements the original NeXT Objective-C runtime support for ABI 0 and ABI 1 (module versions 6 and 7). It initializes NeXT-specific runtime hooks, attaches metadata-section tags, lowers message sends/class and selector references/constant strings, emits v1 NeXT metadata including property and protocol-extension records, and supports legacy Darwin SJLJ Objective-C exceptions.

## Important APIs/data structures
- Main hook installer: `objc_next_runtime_abi_01_init(objc_runtime_hooks *rthooks)`.
- Metadata-tag initialization: `next_runtime_abi_01_init_metadata_attributes()`.
- Runtime initialization: `next_runtime_01_initialize()`.
- Template builders:
  - `build_v1_class_template`
  - `build_v1_category_template`
  - `build_v1_protocol_template`
  - `build_v1_property_template`
  - `build_v1_objc_protocol_extension_template`
  - property/protocol/class extension list template builders
- Reference/message helpers:
  - `next_runtime_abi_01_get_class_reference`
  - `next_runtime_abi_01_build_selector_reference`
  - `next_runtime_abi_01_get_protocol_reference`
  - `next_runtime_abi_01_build_ivar_ref`
  - `next_runtime_abi_01_get_class_super_ref`
  - `next_runtime_abi_01_get_category_super_ref`
  - `next_runtime_abi_01_receiver_is_class_object`
  - `next_runtime_abi_01_get_arg_type_list_base`
  - `next_runtime_abi_01_build_objc_method_call`
- Constant string support:
  - `next_runtime_abi_01_setup_const_string_class_decl`
  - `next_runtime_abi_01_build_const_string_constructor`
- Metadata emission:
  - `objc_generate_v1_next_metadata`
  - protocol/category/class/property generation helpers
  - selector/class reference translation table builders
- Exception helpers:
  - `build_next_objc_exception_stuff`
  - `build_throw_stmt`
  - `objc_build_exc_ptr`
  - `begin_catch`
  - `finish_catch`
  - `finish_try_stmt`
  - legacy SJLJ builders such as `next_sjlj_build_enter_and_setjmp`, `next_sjlj_build_catch_list`, and `next_sjlj_build_try_catch_finally`

## Control flow
- `objc_next_runtime_abi_01_init()` installs NeXT callbacks into `objc_runtime_hooks` and warns when flags are incompatible with ABI<2 expectations, especially exception mode.
- `next_runtime_01_initialize()`:
  - enables Objective-C++ C++-ctor calls by default for NeXT ABIs;
  - interns metadata tag identifiers used for later section placement;
  - defines `SEL`, runtime templates, and builtin messenger functions;
  - sets up direct-dispatch hard-coded-address entry points when available;
  - declares class/meta-class lookup builtins and constant-string/property helpers;
  - builds NeXT exception support declarations.
- Message send lowering in `build_objc_method_call()` chooses among normal, non-nil, super, and stret messengers based on receiver mode, direct-dispatch flag, nil-receiver handling, and target struct-return ABI. It then casts the selected messenger to the precise method signature and emits an `OBJ_TYPE_REF` call.
- Class references have two paths:
  - non-zero-link mode creates static `_OBJC_ClassRefs_*` declarations collected in `cls_ref_chain`;
  - zero-link mode emits direct `objc_getClass` calls and records class references separately.
- Selector references create `_OBJC_SelRef_*` declarations tagged with `meta_sel_refs`.
- Constant strings are lowered to a static constructor object referencing the constant-string class declaration and tagged with `meta_const_str`.
- Metadata emission in `objc_generate_v1_next_metadata()` is the late whole-module pipeline:
  - build metadata templates;
  - iterate `imp_list` to emit class/category structures;
  - finish selector translation tables;
  - emit protocols, symtab, and module descriptor;
  - emit class-reference translations and final string tables.
- Exception lowering has two modes:
  - with `flag_objc_sjlj_exceptions`, `finish_try_stmt()` routes to `next_sjlj_build_try_catch_finally()`, which synthesizes explicit `_objc_exception_data`, `_setjmp`, nested enter/exit calls, catch matching via `objc_exception_match`, optional rethrow storage, and final rethrow logic;
  - otherwise it falls back to regular `TRY_CATCH_EXPR` / `TRY_FINALLY_EXPR` tree construction, though comments indicate this path is not expected for this ABI in practice.

## Dependencies
- GCC tree/type/langhook infrastructure, target ABI hooks, options, and tree iterators.
- Objective-C frontend globals/macros from `objc-act.h`.
- Shared runtime helpers from `objc-runtime-hooks.h`, `objc-runtime-shared-support.h`, `objc-encoding.h`, and metadata tag definitions from `objc-next-metadata-tags.h`.
- Objective-C++ remapping via `objcp-decl.h` when building `OBJCPLUS`.

## Integration points
- Implements the NeXT side of the shared `objc_runtime_hooks` interface.
- Fills and consumes `objc_global_trees`, class/selector/protocol chains, and `imp_list` declared in `objc-act.h`.
- Uses `objc_v2_encode_prop_attr()` and other encoding services to emit ABI 1 property/protocol metadata.
- Depends on metadata tags from `objc-next-metadata-tags.h` so later backend/LTO stages can place declarations into the correct sections.

## Risks
- This is the largest and most stateful file in the set; it concentrates runtime initialization, metadata serialization, ABI dispatch selection, and exception lowering.
- ABI 0/1 compatibility rules, zero-link branching, direct-dispatch support, and property/protocol-extension additions create a wide regression surface.
- The legacy Darwin SJLJ exception synthesis is structurally complex and sensitive to exact statement ordering, temporary variable management, and source-location propagation.
- Metadata correctness depends on attribute tagging, naming conventions, and late emission order, so small local edits can break runtime loading in non-obvious ways.

## Test/build signals
- No dedicated tests or build scripts are embedded here.
- Strong build signals are successful Objective-C and Objective-C++ compilation for NeXT-runtime targets with ABI 0/1 enabled.
- Functional validation should cover selector/class reference emission, property/protocol extension metadata, constant strings, nil-receiver and stret dispatch paths, and `@try/@catch/@finally` with `-fobjc-sjlj-exceptions`.
