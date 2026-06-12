# Research: sources/gcc/gcc/objc/objc-runtime-hooks.h

## Purpose
This header defines the `objc_runtime_hooks` abstraction that lets the GCC Objective-C front end delegate runtime-specific behavior to a selected runtime implementation. It isolates parser and semantic code from ABI-specific details such as metadata layout, selector references, message dispatch calling conventions, constant-string construction, and exception support.

## Important APIs/Data Structures
- `struct objc_runtime_hooks`: central vtable-like structure filled by runtime initializers.
- Initialization hook: `initialize`.
- Metadata declaration hooks: `class_decl`, `metaclass_decl`, `category_decl`, `protocol_decl`, `string_decl`.
- Reference-building hooks: `get_class_reference`, `build_selector_reference`, `get_protocol_reference`, `build_ivar_reference`, `get_class_super_ref`, `get_category_super_ref`.
- Call-lowering hooks: `receiver_is_class_object`, `get_arg_type_list_base`, `build_objc_method_call`.
- Constant-string hooks: `setup_const_string_class_decl`, `build_const_string_constructor`.
- Exception hooks: `build_throw_stmt`, `build_exc_ptr`, `begin_catch`, `finish_catch`, `finish_try_stmt`.
- Emission hook: `generate_metadata`.
- Global instance: `extern objc_runtime_hooks runtime`.
- Runtime selectors: `objc_gnu_runtime_abi_01_init`, `objc_next_runtime_abi_01_init`, `objc_next_runtime_abi_02_init`.

## Control Flow
The front end chooses a runtime initializer based on command-line options such as `-fgnu-runtime` or `-fnext-runtime`. That initializer populates the `runtime` struct with function pointers and constants. Parsing and semantic code then routes runtime-sensitive operations through `runtime.*` instead of branching on ABI details at each call site. Metadata emission is deferred until the front end invokes `runtime.generate_metadata`.

## Dependencies
- Depends on GCC `tree`, `location_t`, `vec<tree, va_gc>`, `string_section`, and Objective-C internal types such as `imp_entry` and `objc_try_context`.
- Consumers include shared Objective-C support code and specific runtime implementations in `objc-next-runtime-abi-02.cc` and related files.

## Integration Points
- Shared support in `objc-runtime-shared-support.cc` uses `runtime.string_decl` and `runtime.protocol_decl`.
- Runtime implementation files fill this interface during `*_init`.
- Parser/semantic code in the Objective-C front end uses the hooks to lower message sends, protocol references, exceptions, and metadata.

## Risks
- The interface is broad and lightly documented; adding new runtime-sensitive behavior can create hidden coupling if the hook set is incomplete.
- Comment notes like “FIXME” and “TODO” indicate known rough edges, such as string-name checks and table-driven runtime selection.
- Any mismatch between hook semantics and front-end expectations can cause ABI-specific miscompiles rather than localized build errors.

## Test/Build Signals
- Pure declaration header; no standalone build behavior.
- Successful builds depend on each runtime implementation populating all required hooks coherently.
- Regression signals would appear as Objective-C runtime-specific failures: wrong metadata sections, bad message sends, broken constant strings, or exception lowering issues.
