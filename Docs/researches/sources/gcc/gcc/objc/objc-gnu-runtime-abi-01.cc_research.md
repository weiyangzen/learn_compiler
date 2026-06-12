# Research: sources/gcc/gcc/objc/objc-gnu-runtime-abi-01.cc

## Purpose
`objc-gnu-runtime-abi-01.cc` implements the GCC Objective-C backend for the GNU runtime, identified here as module/version 8. It initializes runtime hooks, declares runtime entry points and metadata templates, lowers message sends/protocol/class references/constant strings, emits GNU runtime metadata, and wires Objective-C exception lowering onto the GNU unwinder model.

## Important APIs/data structures
- Main entry point: `objc_gnu_runtime_abi_01_init(objc_runtime_hooks *rthooks)`, which fills the runtime hook table.
- Runtime initialization: `gnu_runtime_01_initialize()`.
- Metadata/template builders: `build_selector_template`, `build_selector_table_decl`, `build_class_template`, `build_category_template`, `build_protocol_template`.
- Reference/message helpers:
  - `gnu_runtime_abi_01_get_class_reference`
  - `gnu_runtime_abi_01_build_typed_selector_reference`
  - `gnu_runtime_abi_01_get_protocol_reference`
  - `gnu_runtime_abi_01_build_ivar_ref`
  - `gnu_runtime_abi_01_get_class_super_ref`
  - `gnu_runtime_abi_01_get_category_super_ref`
  - `gnu_runtime_abi_01_get_arg_type_list_base`
  - `gnu_runtime_abi_01_build_objc_method_call`
- Constant-string path:
  - `gnu_runtime_abi_01_setup_const_string_class_decl`
  - `gnu_runtime_abi_01_build_const_string_constructor`
- Metadata emission:
  - `objc_generate_v1_gnu_metadata`
  - `build_module_initializer_routine`
  - class/protocol/category generation helpers and selector/class translation table builders
- Exception support:
  - `objc_eh_runtime_type`
  - `objc_eh_personality`
  - `build_throw_stmt`
  - `objc_build_exc_ptr`
  - `begin_catch`
  - `finish_catch`
  - `finish_try_stmt`

## Control flow
- `objc_gnu_runtime_abi_01_init()` sanitizes unsupported flags (`-fobjc-gc`, `-fobjc-sjlj-exceptions`) and installs all GNU-runtime callbacks into `objc_runtime_hooks`.
- `gnu_runtime_01_initialize()` interns metadata identity tags, declares `SEL`, builds template record types, registers message lookup builtins (`objc_msg_lookup`, `objc_msg_lookup_super`), class lookup builtins, module-exec builtins, and property helper builtins, then enables EH runtime hooks.
- Message send lowering goes through `gnu_runtime_abi_01_build_objc_method_call()`:
  - build a typed selector reference;
  - choose lookup function (`objc_msg_lookup`, direct-dispatch fast path, or super variant);
  - cast the function pointer to the method’s precise ABI signature;
  - call lookup first, then call the resulting method with saved receiver, selector, and user arguments.
- Protocol references create or reuse a static protocol object declaration and also register that object in `objc_static_instances` so the GNU runtime can patch the `isa` pointer at load time.
- Constant strings are lowered to a constructor for `internal_const_str_type`, then wrapped with `objc_add_static_instance()` so the runtime also fixes their `isa`.
- Metadata emission in `objc_generate_v1_gnu_metadata()` is the top-level late pipeline:
  - generate static-instance references first;
  - iterate `imp_list` to emit class/category structures;
  - finish selector translation tables;
  - emit protocols;
  - emit the symtab and module descriptor when needed;
  - synthesize `__objc_gnu_init` calling `__objc_exec_class`;
  - emit class-reference translation entries and final string pools.
- Exception lowering uses the regular EH tree forms:
  - `build_throw_stmt()` becomes a runtime throw call;
  - `objc_build_exc_ptr()` wraps `__builtin_eh_pointer(0)`;
  - catch clauses are accumulated as `CATCH_EXPR`s;
  - `finish_try_stmt()` nests them into `TRY_CATCH_EXPR` and optional `TRY_FINALLY_EXPR`.

## Dependencies
- GCC tree/type construction, lang hooks, options, toplevel support, tree iterators, and EH personality support.
- Objective-C frontend globals/macros from `objc-act.h`.
- Shared runtime helpers from `objc-runtime-hooks.h`, `objc-runtime-shared-support.h`, and `objc-encoding.h`.
- Objective-C++ remapping via `objcp-decl.h` when `OBJCPLUS` is set.

## Integration points
- Consumes and populates many `objc_global_trees` entries declared in `objc-act.h`.
- Uses encoding services from `objc-encoding.h` to build method and property metadata.
- Implements the GNU-runtime half of the generic `objc_runtime_hooks` interface that the rest of the frontend uses.
- Interacts with class/selector/protocol/string chains maintained globally by the frontend.

## Risks
- Large, stateful file with broad responsibility: runtime initialization, message lowering, metadata emission, and exceptions all share global frontend state.
- GNU-runtime metadata relies on late whole-module passes (`objc_generate_v1_gnu_metadata()`), so missing state updates elsewhere can surface as incomplete runtime artifacts.
- Message dispatch correctness depends on accurately rebuilding method ABI signatures before casting the lookup result.
- Exception behavior is split between Objective-C and Objective-C++ modes (`gnu_objc` vs `gxx` personality), making cross-language regressions possible.

## Test/build signals
- No dedicated tests are embedded in the file.
- Strong build signals are successful Objective-C and Objective-C++ compilation for GNU-runtime targets and successful linking against the generated builtins/hook setup.
- Functional signals should cover metadata generation, selector/class/protocol references, constant strings, and `@try/@catch/@throw` on GNU-runtime builds.
