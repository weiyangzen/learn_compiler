# Chunk Research: chunk_fb725057545a_0001

Source: `sources/gcc/gcc/objc/objc-act.cc`, lines 1-8267.

## Scope

This chunk covers the first 8267 lines of GCC's Objective-C/Objective-C++ semantic action implementation. It includes file-level declarations, frontend initialization, class/category/protocol parsing actions, Objective-C property handling, dot-syntax lowering, message lookup and dispatch construction, exception/synchronization lowering, constant string construction, class/interface/protocol registries, ivar validation, protocol conformance checks, class finishing, and most `@synthesize`/`@dynamic` property implementation support. The range ends just as `lookup_protocol` begins, so protocol lookup internals continue in the next chunk.

## APIs and Entry Points

- Frontend lifecycle and finalization:
  - `objc_init`
  - `objc_write_global_declarations`
  - `objc_finish_function`
- Parser semantic actions for Objective-C declarations:
  - `objc_start_class_interface`, `objc_start_category_interface`, `objc_start_protocol`
  - `objc_continue_interface`, `objc_finish_interface`
  - `objc_start_class_implementation`, `objc_start_category_implementation`
  - `objc_continue_implementation`, `objc_finish_implementation`
  - `objc_set_visibility`, `objc_set_method_opt`
  - `objc_add_property_declaration`
  - `objc_build_method_signature`, `objc_add_method_declaration`, `objc_start_method_definition`
  - `objc_add_instance_variable`
  - `objc_declare_class`, `objc_declare_alias`
  - `objc_add_synthesize_declaration`, `objc_add_dynamic_declaration`
- Expression-building hooks:
  - `objc_maybe_build_component_ref`
  - `objc_build_class_component_ref`
  - `objc_maybe_build_modify_expr`
  - `objc_build_incr_expr_for_property_ref`
  - `objc_build_message_expr`, `objc_finish_message_expr`
  - `objc_build_protocol_expr`, `objc_build_selector_expr`
  - `objc_build_throw_stmt`, `objc_build_synchronized`
  - `objc_generate_write_barrier`
- Type and declaration helper APIs used by the C/C++ frontends:
  - `objc_create_temporary_var`
  - `objc_common_type`, `objc_compare_types`, `objc_have_common_type`
  - `objc_get_protocol_qualified_type`
  - `objc_build_component_ref`
  - `objc_check_decl`, `objc_check_global_decl`
  - `objc_get_class_ivars`, `objc_detect_field_duplicates`
  - `objc_is_class_name`, `objc_is_id`, `objc_is_object_ptr`, `objc_is_public`
  - `objc_is_property_ref`, `objc_non_constant_expr_p`
  - `objc_build_string_object`, `objc_build_constructor`, `get_objc_string_decl`
- Runtime-facing helpers:
  - `add_class_reference`
  - `objc_get_class_reference`
  - `build_function_type_for_method`
  - `objc_build_keyword_decl`
  - `objc_build_property_setter_name`

Most implementation details are static helpers. Major static subsystems in this chunk include property lookup/synthesis, method/protocol lookup, interface/class map management, ivar and class-template construction, Objective-C exception state, and method registry maintenance.

## State

- `objc_global_trees[OCTI_MAX]` stores the frontend's shared tree nodes declared in `objc-act.h`.
- Method prototype maps:
  - `instance_method_map`
  - `class_method_map`
  These map selector identifiers to either one method tree or a `TREE_VEC` of incompatible prototypes.
- Class-name maps:
  - `class_name_map` records known class names from declarations.
  - `alias_name_map` records `@compatibility_alias` mappings.
  - `interface_map` maps class identifiers to interface tree nodes.
- Implementation tracking:
  - `imp_list`, `imp_count`, and `cat_count` track class/category implementations for metadata emission and method force-output marking.
  - `objc_interface_context`, `objc_implementation_context`, `implementation_template`, `objc_ivar_context`, `objc_method_context`, and `objc_ivar_chain` are referenced and mutated throughout; their declarations are outside this file or earlier headers.
  - `method_slot` is reset for each implementation and used later when method implementation labels are generated outside this range.
- Property and protocol state:
  - `objc_method_optional_flag` tracks whether methods/properties in a protocol are currently `@optional`.
  - `objc_in_class_extension` distinguishes a class extension from the main `@interface`.
  - `IMPL_PROPERTY_DECL` chains copied property declarations for `@synthesize`/`@dynamic` processing.
- Ivar state:
  - `objc_ivar_visibility` and `objc_default_ivar_visibility` hold current/default ivar visibility.
  - `objc_collecting_ivars` gates duplicate-field checking while class templates are being built.
- String literal state:
  - `string_htab` uniques Objective-C constant string objects by literal content.
  - `string_layout_checked` caches validation of the configured constant-string class layout.
- Exception state:
  - `cur_try_context` tracks nested `@try` parsing, catch/finally bodies, current catch, and source locations.
  - `local_variables_to_volatilize` records locals that must be marked volatile for SJLJ exception handling.
- Diagnostics and message state:
  - `errbuf` is a reusable text buffer for generated type/declaration names.
  - `current_objc_message_selector` exposes the selector currently being checked for argument diagnostics.
  - `should_call_super_dealloc` is reset when `[super dealloc]` is seen.
- `runtime` is an `objc_runtime_hooks` table selected during `objc_init`; many important actions are delegated through it.

## Dependencies

This chunk depends on GCC core tree, c-family, C or C++ frontend, gimplification, cgraph, diagnostics, language hooks, and target hooks:

- Core GCC headers: `tree.h`, `stringpool.h`, `stor-layout.h`, `attribs.h`, `function.h`, `toplev.h`, `debug.h`, `cgraph.h`, `tree-iterator.h`, `gimple-expr.h`, `gimplify.h`.
- C/C++ frontend integration:
  - Objective-C++ includes `cp/cp-tree.h` and uses C++ helpers such as `finish_class_member_access_expr`, `finish_function`, `finish_return_stmt`, `push_lang_context`, and C++ type predicates.
  - Objective-C includes `c/c-tree.h`, `c/c-lang.h`, and uses C helpers such as `build_component_ref`, `c_begin_compound_stmt`, `c_finish_return`, and `in_statement`.
- Objective-C local headers:
  - `objc-act.h` for tree accessors, globals, and type codes.
  - `objc-map.h` for GC-managed maps.
  - `objc-runtime-hooks.h` and `objc-runtime-shared-support.h` for runtime-specific metadata, dispatch, exceptions, selectors, class references, and property-struct helpers.
  - `objc-encoding.h` for method prototype encoding setup.
- Target hooks can override constant string construction through `targetcm.objc_construct_string_object`.

## Control Flow

Initialization starts in `objc_init`. It initializes interface/method/class maps, calls the C or C++ common frontend initializer, optionally prints structure return ABI information for `-print-runtime-info`, initializes Objective-C type encodings, chooses GNU or NeXT runtime hooks, sets default ivar visibility, and calls `synth_module_prologue`.

`synth_module_prologue` temporarily disables debug output, declares fundamental Objective-C typedefs and record references (`id`, `instancetype`, `Class`, `SEL`, `Protocol`, `objc_super`), builds common exception/synchronization builtins, calls the selected runtime initializer, declares common property helper functions, declares the constant string class, prepares `self`/`_cmd` identifiers, and builds fast-enumeration state support.

Class and protocol parsing flows through `start_class`, `continue_class`, and `finish_class`:

- `start_class` validates scope and superclass availability, creates or reopens class/category/protocol nodes, records protocols, checks duplicate implementations/interfaces, associates category interfaces with their classes, handles class extensions, stores class attributes, and sets implementation templates.
- `continue_class` builds class static templates, creates implementation metadata entries through runtime hooks, records `imp_list` entries, and returns inherited ivar chains where needed.
- `finish_class` performs end-of-context work:
  - For implementations, it generates synthesized property accessors and checks declared methods and protocols.
  - For category implementations, it finds the category interface, generates property accessors, and checks category methods/protocols.
  - For interfaces, categories, and protocols, it turns property declarations into implicit getter/setter method declarations.

Property declaration handling in `objc_add_property_declaration` validates the context and field-like declaration, parses grouped attributes, resolves conflicts and duplicates, computes getter/setter names, checks inherited/category/protocol property compatibility, applies nullability metadata, creates a `PROPERTY_DECL`, and chains it to `CLASS_PROPERTY_DECL`. It also handles class extensions that legitimately refine a readonly property into readwrite.

Dot syntax is lowered in two stages:

- `objc_maybe_build_component_ref` handles `object.property`. It identifies the receiver as `id`, `Class`, typed object pointer, `self`, or `super`; searches declared properties in interfaces, categories, superclasses, and protocols; and falls back to artificial properties based on matching getter/setter methods.
- `objc_build_class_component_ref` handles `ClassName.property` by making a class reference and finding class accessors.
- Both create a `PROPERTY_REF` with an eager getter call when a getter exists. This eager construction ensures selector/runtime tables see the getter before later gimplification.

Property mutation is intercepted by:

- `objc_maybe_build_modify_expr`, which turns `object.property = rhs` into a setter call wrapped in a compound expression that still evaluates to `rhs`, using a temporary if `rhs` has side effects.
- `objc_build_incr_expr_for_property_ref`, which expands pre/post increment and decrement into getter, setter, and temporary-variable compound expressions.

Message sending flows through `objc_build_message_expr` and `objc_finish_message_expr`. The builder computes unary or keyword selector names and normalizes argument lists. The finisher determines whether the receiver is `self`, `super`, a class object, a generic `id`/`Class`, a typed object, or an invalid type. It searches methods in protocols, interfaces, categories, superclasses, local implementations, and global selector maps, emits warnings for missing or ambiguous methods, records deprecation/unavailability when appropriate, and delegates final call construction to `runtime.build_objc_method_call`.

Objective-C type compatibility is handled by `objc_compare_types`, `objc_common_type`, and `objc_have_common_type`. The comparison accepts Objective-C object pointers, `id`, `Class`, protocol-qualified object types, and `NSObject`-attributed pointers. It performs covariant return and contravariant argument checks for function pointers, inheritance checks, protocol-conformance checks, and warning selection based on assignment, initialization, return, comparison, and silent property-specialization modes.

Exception and synchronization lowering is runtime-driven:

- `objc_begin_try_stmt`, `objc_begin_catch_clause`, `objc_finish_catch_clause`, `objc_build_finally_clause`, and `objc_finish_try_stmt` maintain `cur_try_context`, validate catch parameter types, warn about shadowed catches, and delegate runtime-specific catch/try construction.
- `objc_build_throw_stmt` validates thrown objects or rethrow context and delegates throw construction to the runtime.
- `objc_build_synchronized` lowers `@synchronized(obj) body` into `objc_sync_enter`, a synthesized `@try`, and a `@finally` calling `objc_sync_exit`.

Ivar and class-layout handling includes:

- `objc_build_struct`, which creates the C record layout for an Objective-C class, prepends a packed superclass field, preserves Objective-C protocol/interface metadata across `finish_struct`, and installs BINFO inheritance.
- `build_private_template`, which creates the static class template and copies class deprecation/unavailability flags.
- `add_instance_variable`, which rejects unknown-sized fields, C flexible array members, and invalid Objective-C++ ivar types, warns or errors for non-POD C++ ivars, encodes visibility in `TREE_PUBLIC`/`TREE_PRIVATE`/`TREE_PROTECTED`, and appends to `CLASS_RAW_IVARS`.
- `objc_detect_field_duplicates`, which checks current and superclass ivars using direct comparison for small cases and a hashtable for large cases.
- `objc_is_public`, which enforces `@public`, `@protected`, and `@private` access rules, with special handling inside implementations.

`@synthesize`/`@dynamic` flows are visible through line 8267:

- `objc_add_synthesize_declaration` validates implementation context, rejects categories, finds the class interface, and records copied property declarations with selected ivars.
- `objc_add_synthesize_declaration_for_property` verifies the property exists, the ivar exists in the same class, types are compatible, bit-field ivars are only used with `assign, nonatomic`, and no earlier synthesized property uses the same ivar.
- `objc_synthesize_getter` and `objc_synthesize_setter` are called at `finish_class` time. They skip user-provided accessors, copy the interface method declaration, start a method definition, and generate direct ivar access or runtime helper calls depending on `assign`/`retain`/`copy` and `atomic`/`nonatomic`.
- `objc_add_dynamic_declaration` and its per-property helper record copied property declarations marked `PROPERTY_DYNAMIC`, allowing required accessor methods to be omitted.

Constant string handling validates the configured constant string class layout, allows target/runtimes to build special string objects, uniques string object constructors through `string_htab`, and returns typed addresses of runtime-specific constant string constructors.

## Risks and Edge Cases

- The file is a dense integration point between parser actions, C/C++ frontend internals, GCC tree layout, runtime hooks, diagnostics, and metadata generation. Small changes can break Objective-C, Objective-C++, or one runtime while leaving the other unaffected.
- Several paths rely on globally current context (`objc_interface_context`, `objc_implementation_context`, `implementation_template`, `objc_method_context`, `self_decl`, `UOBJC_SUPER_decl`). Delayed lowering, templates, or error recovery can expose stale-context bugs.
- Property dot-syntax eagerly builds getter calls before knowing whether a property reference will later become a setter. This intentionally over-registers some selectors; changes in selector-table generation or gimplification ordering could reintroduce missing-selector bugs.
- `objc_add_property_declaration` appears to set `property_nonatomic` when processing the `class` property attribute, while `property_class` remains false. That is either a subtle intentional compatibility choice or a likely field-assignment bug visible in this chunk.
- Method attributes are applied by temporarily replacing a method node's `TREE_TYPE` with a synthesized function type. The code filters attributes carefully, but this is explicitly called hacky and is sensitive to future attribute semantics.
- `objc_decl_method_attributes` copies the `nonnull` attribute node but appears to iterate and mutate `TREE_VALUE (attribute)` rather than the copied node's values. If that is not intentional sharing, it can mutate the original attribute chain.
- `objc_build_property_setter_name` returns a static buffer. Current callers immediately intern or consume the name, but using the returned pointer across another call would be unsafe.
- `OBJC_GEN_METHOD_LABEL` can collide for selectors where underscores and colons normalize to the same string; the comment documents this as an existing ABI/name-generation limitation.
- Interface/category lookup uses identifier pointer equality in some places and map lookups elsewhere. Alias resolution, typedefs, class extensions, and Objective-C++ namespace restrictions are handled in multiple paths and can diverge.
- `objc_compare_types` intentionally returns true after issuing warnings for many incompatible Objective-C type combinations. Callers must understand that "true" can mean "accepted with diagnostics", not strict compatibility.
- `lookup_method_static` falls back from missing class methods to instance methods on root classes unless explicitly disabled. This mirrors runtime behavior but can surprise property and message diagnostics.
- The class struct builder preserves `TYPE_OBJC_INFO` across `finish_struct` by copying lang-specific state manually. This is fragile because it depends on C frontend behavior around type variants.
- Exception support marks locals volatile for SJLJ only after parsing the function. This avoids warnings but depends on `objc_finish_function` being reached and on all needed locals having been collected.
- Constant string construction performs one-time layout validation and then caches success/failure. A failed check makes later string literals return `error_mark_node`.
- Some error paths call `exit (FATAL_EXIT_CODE)` for missing category class interfaces. These are hard exits rather than recoverable diagnostics.
- Objective-C++ support is conditional throughout. Template-dependent receivers defer message/class-reference lowering, while non-template paths lower immediately.

## Unresolved Cross-Chunk References

The following visible declarations or calls are implemented after line 8267 or outside this source file:

- `lookup_protocol` starts at line 8267 and its body is outside this chunk.
- Protocol creation/forward declaration flows after the boundary include `objc_declare_protocols`, `start_protocol`, and likely additional protocol map details.
- Method-definition machinery declared or called here but implemented later includes `really_start_method`, `start_method_def`, `objc_finish_method_definition`, `objc_decay_parm_type`, `comp_proto_with_proto`, and later method label/debug-print helpers.
- Runtime hook implementations are outside this chunk in runtime-specific Objective-C files. Important unresolved hooks include `runtime.initialize`, `runtime.generate_metadata`, `runtime.build_objc_method_call`, `runtime.get_class_reference`, `runtime.receiver_is_class_object`, exception hooks, selector/protocol reference builders, and constant-string builders.
- Fast enumeration support is only initialized here through `build_fast_enumeration_state_template`; the main fast-enumeration lowering begins well after this chunk.
- Diagnostic string helpers declared near the top, such as `gen_type_name`, `gen_type_name_0`, `gen_method_decl`, and `gen_declaration`, are implemented later.
- Gimplification hooks for `PROPERTY_REF` and `MESSAGE_SEND_EXPR` are outside this range, even though this chunk creates those tree codes.
- `objc_type_valid_for_messaging`, `objc_lookup_ivar`, `is_ivar`, `lookup_category`, and many `objc_global_trees` accessors/macros are defined in headers or later chunks.
- Final Objective-C-specific `__has_feature`, format-argument checking, pretty-printing, demangling, and debug dumping are outside this requested range.
