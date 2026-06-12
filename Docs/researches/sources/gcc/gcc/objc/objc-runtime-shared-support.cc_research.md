# Research: sources/gcc/gcc/objc/objc-runtime-shared-support.cc

## Purpose
This file implements runtime-independent Objective-C metadata and declaration helpers shared by multiple runtimes. It centralizes struct/template construction, string pooling, descriptor initializers, protocol reference handling, module descriptor emission, ivar/method table construction, and final string-table output.

## Important APIs/Data Structures
- Shared global tree table: `tree objc_rt_trees[OCTI_RT_META_MAX]`.
- Struct/declaration builders: `objc_start_struct`, `objc_finish_struct`, `build_sized_array_type`, `add_field_decl`, `start_var_decl`, `finish_var_decl`.
- Selector/string helpers: `build_selector`, `add_objc_string`, `generate_strings`.
- Metadata template builders: `build_super_template`, `build_method_template`, `build_method_prototype_template`, `build_method_list_template`, `build_method_prototype_list_template`, `build_ivar_template`, `build_ivar_list_template`.
- Metadata initializers: `build_descriptor_table_initializer`, `build_dispatch_table_initializer`, `build_ivar_list_initializer`, `init_module_descriptor`.
- Metadata emitters: `build_module_descriptor`, `build_next_selector_translation_table`, `generate_protocol_references`.
- Internal string pools: `class_names_chain`, `meth_var_names_chain`, `meth_var_types_chain`, `prop_names_attr_chain`, with monotonically increasing indices for generated symbol names.

## Control Flow
The file starts by abstracting struct construction through `objc_start_struct` and `objc_finish_struct`, which call into either the C front end or Objective-C++ bridge layer. Template builders then create canonical struct layouts used by runtime-specific emitters. During semantic processing, helpers like `add_objc_string` intern identifiers into section-specific chains and lazily create runtime-specific string decls through `runtime.string_decl`. When metadata emission runs, runtime back ends call helpers such as `build_dispatch_table_initializer`, `build_ivar_list_initializer`, and `build_module_descriptor` to assemble tree constructors. At the end of the pipeline, `generate_strings` finishes every deferred string variable declaration with actual character-array initializers.

## Dependencies
- Includes GCC core/tree headers, Objective-C front-end state from `objc-act.h`, and runtime hook API from `objc-runtime-hooks.h`.
- Under `OBJCPLUS`, depends on the bridge layer in `objcp-decl.h`.
- Uses Objective-C encoding helpers from `objc-encoding.h` and NeXT metadata tag constants from `objc-next-metadata-tags.h`.

## Integration Points
- Runtime-specific files such as `objc-next-runtime-abi-02.cc` call these helpers while constructing ABI-specific metadata.
- The global `runtime` hooks are used for runtime-specific string/protocol/class declaration creation.
- `flag_gen_declaration` consumers use `dump_interface` and `gen_declaration_file` indirectly through metadata generation flows.

## Risks
- Much of the file manipulates global front-end state and delayed declaration chains, so ordering matters.
- Comments note that some responsibilities are still split with `objc-act.c`, which increases maintenance risk.
- String pooling and deferred finalization depend on callers eventually invoking `generate_strings`; omission would leave declarations unfinished.
- Objective-C++ mode depends on bridge remapping staying semantically compatible with the C front-end helpers assumed here.

## Test/Build Signals
- Build signal is successful compilation in both Objective-C and Objective-C++ modes.
- Behavioral signals include correct metadata struct layouts, selector/string emission, module descriptor generation, and protocol forward-reference handling.
- Regressions would appear as malformed runtime metadata, missing string constants, wrong selector references, or ObjC++-only build failures.
