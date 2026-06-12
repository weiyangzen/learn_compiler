# Research: sources/gcc/gcc/objc/objc-next-runtime-abi-02.cc

## Purpose
This file implements GCC’s Objective-C support for the NeXT runtime ABI version 2, used on 64-bit Darwin/OSX targets. It is the ABI-specific engine for runtime hook registration, metadata layout construction, message-send lowering, selector/class/protocol reference materialization, ivar offset handling, constant strings, and Objective-C exception interop.

## Important APIs/Data Structures
- Runtime hook entry point: `objc_next_runtime_abi_02_init`.
- Per-runtime global tree table: `objc_v2_global_trees[OCTI_V2_MAX]`.
- Key template/tree slots include class, category, protocol, ivar, property, message-ref, selector, IMP, cache/vtable, and exception helper decls.
- Metadata-related containers:
- `classrefs`, `class_super_refs`, `metaclass_super_refs`
- `msgrefs`
- `protrefs`, `protlist`
- `class_list`, `nonlazy_class_list`, `category_list`, `nonlazy_category_list`
- `ivar_offset_refs`
- `ehtype_list`
- Important local structs:
- `class_ro_t`, `class_t`
- `ident_data_tuple`
- `msgref_entry`
- `prot_list_entry`
- `ivarref_entry`
- Core routines:
- initialization: `next_runtime_02_initialize`, `next_runtime_abi_02_init_metadata_attributes`
- metadata generation: `objc_generate_v2_next_metadata`, `generate_v2_class_structs`, `generate_v2_category`, `generate_v2_protocols`
- reference tables: `build_v2_message_ref_translation_table`, `build_v2_classrefs_table`, `build_v2_super_classrefs_table`, `build_v2_protocol_list_translation_table`, `build_v2_protocol_list_address_table`, `build_v2_ivar_offset_ref_table`, `build_v2_address_table`
- exception support: `build_v2_ehtype_template`, `build_v2_eh_catch_objects`, `next_runtime_02_eh_type`, `build_throw_stmt`, `objc_build_exc_ptr`, `begin_catch`, `finish_catch`, `finish_try_stmt`

## Control Flow
Initialization begins in `objc_next_runtime_abi_02_init`, which allocates an extern-name hash table, normalizes option state, and fills the `objc_runtime_hooks` vtable. Later, `next_runtime_02_initialize` constructs common type templates, installs metadata-section identification attributes, declares builtin runtime entry points such as `objc_msgSend*`, `objc_getClass`, and `objc_copyStruct`, and builds exception-support declarations.

During semantic processing, hook callbacks create class/category/protocol/string declarations, selector references, ivar references, superclass references, and message-send expressions using ABI v2 conventions. The file records many of these requests into vectors instead of emitting them immediately.

Final metadata emission happens in `objc_generate_v2_next_metadata`. It iterates `imp_list`, dumping interfaces if `-gen-decls` is enabled, then generating either class or category metadata bodies. After per-implementation emission, it flushes deferred selector tables, message-ref tables, protocol objects, class references, superclass references, ivar-offset references, protocol-label tables, class/category address tables, exception catch objects, and finally the shared string tables. Exception lowering integrates with GCC EH by constructing Objective-C-specific catch descriptors and `TRY_CATCH_EXPR` / `TRY_FINALLY_EXPR` combinations around runtime calls such as `objc_begin_catch` and `objc_end_catch`.

## Dependencies
- Includes GCC tree/core headers plus Objective-C front-end state from `objc-act.h`.
- Uses shared helpers from `objc-runtime-shared-support.h`.
- Uses Objective-C encoding and metadata tag support from `objc-encoding.h` and `objc-next-metadata-tags.h`.
- Under `OBJCPLUS`, depends on `objcp-decl.h` for front-end bridging.
- Uses target/options infrastructure (`target.h`, `opts.h`) and language hooks.

## Integration Points
- Fills the `objc_runtime_hooks` interface declared in `objc-runtime-hooks.h`.
- Relies on shared support for struct construction, string pooling, dispatch/ivar initializer construction, protocol-reference traversal, and final string emission.
- Consumes global Objective-C front-end state such as `imp_list`, interface lookup, method/property/ivar descriptors, and command-line flags.
- Exception path integrates with GCC’s generic EH machinery and C++ typeinfo path in ObjC++ mode.

## Risks
- This is a large, stateful ABI implementation with many deferred side tables, so ordering bugs are a real risk.
- Several behaviors are version-gated by `flag_next_runtime`, making subtle ABI-era regressions possible.
- Metadata symbol names, attributes, and section tags must align with the Darwin runtime and LTO expectations.
- Exception support mixes Objective-C-specific and generic GCC EH machinery; ObjC and ObjC++ interactions are especially sensitive.
- Comments note removed or incomplete areas such as class ivars and TODOs around cleanup, sectioning, and protocol visibility.

## Test/Build Signals
- Strong build signal is successful `cc1obj`/`cc1objplus` compilation for Darwin NeXT ABI v2 configurations.
- Functional signals include correct message-send lowering, class/category/protocol metadata emission, ivar offset references, constant-string support, `-gen-decls` output, and Objective-C exception catch/throw behavior.
- Regressions would likely appear as Darwin runtime link/load failures, incorrect metadata sections, broken `@selector`/`@protocol` references, or Objective-C exception misbehavior.
