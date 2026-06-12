# Research: sources/gcc/gcc/objc/objc-runtime-shared-support.h

## Purpose
This header declares Objective-C runtime support helpers shared across runtime variants. It exposes constructors for metadata templates, string pooling, declaration helpers, protocol/reference generation, and a compatibility surface used by both Objective-C and Objective-C++ builds.

## Important APIs/Data Structures
- Struct/field builders: `objc_start_struct`, `objc_finish_struct`, `add_field_decl`, `build_sized_array_type`.
- Declaration helpers: `start_var_decl`, `finish_var_decl`.
- String helpers: `my_build_string`, `my_build_string_pointer`, `add_objc_string`, `get_objc_string_decl`.
- Semantic lookup helpers: `lookup_interface`, `add_class_reference`, `objc_build_component_ref`.
- Function helpers: `objc_start_function`, `objc_get_parm_info`, `objc_push_parm`, `build_function_type_for_method`.
- Metadata-template builders: `build_method_template`, `build_method_prototype_template`, `build_method_list_template`, `build_ivar_template`, `build_ivar_list_template`, `build_protocol_initializer`, `build_descriptor_table_initializer`, `build_dispatch_table_initializer`.
- Metadata emission helpers: `build_next_selector_translation_table`, `generate_protocol_references`, `build_module_descriptor`, `generate_strings`.
- Diagnostics/debugging: `diagnose_missing_method`, `dump_interface`, `gen_declaration_file`.

## Control Flow
This header does not implement logic itself; it defines the shared helper API used by runtime back ends. Runtime implementations call into these helpers while building metadata templates, declaration nodes, selector/string pools, and final output objects. During Objective-C++ builds, the `OBJCPLUS` variants adjust function signatures so shared code can compile without the C front end.

## Dependencies
- Requires GCC tree machinery and Objective-C front-end globals/types.
- Depends on conditional `OBJCPLUS` declarations to bridge into the C++ front end.
- Implemented primarily by `objc-runtime-shared-support.cc`, with some declarations still noted as “left in obj-act.c for now”.

## Integration Points
- Runtime implementations such as `objc-next-runtime-abi-02.cc` consume these helpers extensively.
- Objective-C++ bridge code in `objcp-decl.h`/`.cc` supplies compatible struct/function-building behavior for shared code when the C front end is absent.
- `dump_interface` and `gen_declaration_file` connect metadata emission to `-gen-decls`.

## Risks
- The header exposes a transitional API surface; several comments indicate incomplete migration from `objc-act.c`.
- Split ownership across shared support and legacy files increases the chance of semantic drift.
- `OBJCPLUS` signature bifurcation means any prototype mismatch can break only one language mode.

## Test/Build Signals
- Header-only declarations; build success depends on all referenced helpers being defined in the active front-end configuration.
- Good integration is signaled by successful Objective-C and Objective-C++ metadata emission, string generation, and declaration dumping.
- Missing or stale declarations would surface as compile/link failures in runtime support files.
