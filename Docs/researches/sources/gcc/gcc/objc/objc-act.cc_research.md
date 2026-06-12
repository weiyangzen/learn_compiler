# Research: sources/gcc/gcc/objc/objc-act.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_fb725057545a_0001: lines 1-8267
- chunk_3d07ee1fe86c_0002: lines 8268-10393

## Synthesized Findings

### chunk_fb725057545a_0001 lines 1-8267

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


### chunk_3d07ee1fe86c_0002 lines 8268-10393

# Chunk Research: chunk_3d07ee1fe86c_0002

Source: `sources/gcc/gcc/objc/objc-act.cc`
Line range: 8268-10393

## Scope

This chunk covers the final large slice of GCC's Objective-C front-end action file. It starts in the body of `lookup_protocol` and continues through protocol declaration/definition helpers, Objective-C method parameter and function lowering, method signature comparison, `super` receiver construction, method-finish cleanup, diagnostic pretty printers, ivar lookup, Objective-C-specific gimplification, fast enumeration lowering, NSString format hooks, tree-code registration, and Objective-C `__has_feature` registration. The range ends at the generated GTY include.

The opening boundary is not function-aligned: `lookup_protocol` begins just before this chunk at line 8266. The rest of the range is function-aligned. Many data structures and globals used here, such as protocol chains, class implementation context, Objective-C builtin type nodes, runtime hooks, and parser entry points, are defined or initialized in earlier chunks.

## APIs And Entry Points

Externally visible functions in this chunk include:

- `objc_declare_protocol`: records a forward protocol declaration, applies `deprecated` and `unavailable` attributes, and warns for ignored protocol attributes.
- `objc_push_parm` and `objc_get_parm_info`: accumulate Objective-C method parameters and translate them into C or C++ front-end parameter data.
- `objc_start_function`: constructs and starts a static backing C/C++ function for Objective-C runtime-generated functions and methods.
- `objc_clear_super_receiver`: drops cached `_S`/`struct objc_super` state when leaving the scope in which it was declared.
- `objc_finish_method_definition`: finalizes method body state, encodes the method prototype, clears method context, and warns about missing `[super dealloc]`.
- `dump_interface`: emits an `@interface`-like textual dump for `-gen-decls` and debugging.
- `objc_maybe_printable_name` and `objc_printable_name`: provide Objective-C-aware names for diagnostics.
- `objc_diagnose_private_ivar` and `objc_lookup_ivar`: implement private-ivar diagnostics and implicit ivar lookup inside methods.
- `objc_rewrite_function_call`: rewrites selected cast-through function calls as `OBJ_TYPE_REF`.
- `objc_gimplify_expr`: Objective-C/Objective-C++ gimplification hook for `OBJ_TYPE_REF` and `PROPERTY_REF`.
- `objc_finish_foreach_loop`: lowers Objective-C fast enumeration syntax into explicit statement trees.
- `objc_string_ref_type_p` and `objc_check_format_arg`: support format-argument checking integration.
- `objc_common_init_ts` and `objc_common_register_features`: register Objective-C-specific tree code classes and `__has_feature` names.

Important static helpers defined here include `start_protocol`, `objc_decay_parm_type`, `synth_self_and_ucmd_args`, `start_method_def`, `objc_types_are_equivalent`, `objc_types_share_size_and_alignment`, `comp_proto_with_proto`, `objc_type_valid_for_messaging`, `really_start_method`, `get_super_receiver`, `gen_declaration`, `gen_type_name_0`, `gen_type_name`, `gen_method_decl`, `objc_demangle`, `objc_gimplify_property_ref`, `build_fast_enumeration_state_template`, and `objc_nonfragile_abi_p`.

## Protocol Handling

`lookup_protocol` scans the global `protocol_chain` for a matching `PROTOCOL_NAME`. On a hit it emits an error for unavailable protocols, optionally warns for deprecated protocols, optionally calls `check_that_protocol_is_defined`, and returns the protocol tree. Misses return `NULL_TREE`.

`objc_declare_protocol` implements `@protocol Name;` forward declarations. It rejects non-global Objective-C++ namespace placement, filters attributes down to `deprecated` and `unavailable`, warns on ignored attributes, and only allocates a new `PROTOCOL_INTERFACE_TYPE` node when `lookup_protocol` finds no prior declaration. New protocol nodes get a language slot vector, name, null conformance list, global registration via `add_protocol`, `PROTOCOL_DEFINED = 0`, and no forward-decl tree.

`start_protocol` implements full protocol definitions. It performs the same namespace and attribute filtering, looks up an existing protocol without warning, then either creates a new protocol node or upgrades a forward declaration to defined state. It resolves inherited/adopted protocols with `lookup_and_install_protocols`, registers new protocols with `add_protocol`, and calls `check_protocol_recursively` to catch recursive protocol conformance. Duplicate full definitions are only warned. Attributes are stored on `TYPE_ATTRIBUTES`, and deprecation/unavailability flags are propagated onto the protocol node.

Risk: both declaration paths duplicate attribute filtering logic. Any future protocol attribute support must update both `objc_declare_protocol` and `start_protocol`. The protocol list is a simple chain keyed by identifier pointer equality, so correctness depends on GCC identifier interning and on earlier chunk behavior for `add_protocol`, `lookup_and_install_protocols`, and recursive protocol checking.

## Method Parameters And Backing Functions

`objc_decay_parm_type` applies C-style array/function parameter decay to Objective-C method parameter types. `objc_push_parm` appends parameters to the GTY global `objc_parmlist`; it preserves error-typed parameters for recovery, rebuilds a `PARM_DECL` after decay, computes `DECL_ARG_TYPE` through language hooks, applies relevant type qualifiers to the declaration, and appends it with `chainon`.

`objc_get_parm_info` has separate Objective-C++ and Objective-C paths. Objective-C++ simply returns and clears `objc_parmlist`. Objective-C creates a temporary parameter scope, pushes and finishes each parameter declaration, asks the C front end for `struct c_arg_info`, pops the scope, and clears the global list. This means `objc_parmlist` is single-use state shared by method-definition setup.

`synth_self_and_ucmd_args` injects the implicit first two method parameters: `self` and `_cmd`. Instance methods use `objc_instance_type` for `self`; class methods and other contexts use `objc_object_type`. `_cmd` uses `objc_selector_type`.

`start_method_def` converts an Objective-C method declaration into a static function definition. It sets `should_call_super_dealloc` for non-root `dealloc` methods, records `objc_method_context`, clears cached `UOBJC_SUPER_decl`, synthesizes `self` and `_cmd`, appends keyword selector parameters and any additional arguments or ellipsis state, gets front-end parameter info, and calls `really_start_method`.

`really_start_method` generates a unique backend function label using `OBJC_GEN_METHOD_LABEL`, class/category names, selector name, and `method_slot`. It enters C linkage for Objective-C++, builds the method function type with `build_function_type_for_method`, starts the function via `objc_start_function`, records `self_decl`, suppresses unused warnings for `self` and `_cmd`, stores the backing `FUNCTION_DECL` in `METHOD_DEFINITION`, and checks the method against the interface/category template. If a matching interface declaration exists, it warns on incompatible prototypes and propagates deprecation, unavailability, and `noreturn`. If no declaration exists, it adds a copy of the implementation method to the interface or category so later dispatch lookups can see it.

`objc_start_function` is also used by runtime support outside method lowering. It builds a `FUNCTION_DECL`, marks it static and used, applies attributes, and starts the function through either C++ `start_preparsed_function` or the C front end's `pushdecl`/parameter-scope/result-decl path.

Risk: `really_start_method` relies on `implementation_template`, `objc_implementation_context`, `method_slot`, and `imp_list` invariants maintained by earlier implementation-parsing code. The generated label buffer uses `alloca` sized from string lengths and a fixed margin; this is common local style but still tightly coupled to the method-label macro format.

## Method Type Compatibility

`objc_types_are_equivalent` compares types for Objective-C method overloading/signature purposes. It strips matching pointer or array indirections, compares main variants, and then compares Objective-C protocol lists as unordered sets using `lookup_protocol_in_reflist`. Duplicate protocols in either list are tolerated by checking both directions rather than relying on list length.

`objc_types_share_size_and_alignment` is a looser compatibility predicate based on `TYPE_SIZE` and `TYPE_ALIGN`.

`comp_proto_with_proto` compares two method prototypes. It first guards selector-name identity, then compares return types and all explicit selector argument types, decaying array/function parameters before comparison. In strict mode, type equivalence is required; in non-strict mode, same size/alignment is allowed. It also compares additional argument lists and the ellipsis marker. The implicit `self` and `_cmd` parameters are intentionally skipped because their types are fixed by Objective-C method ABI.

Risk: the code contains FIXME comments about whether argument types should be decayed for comparison; the current implementation does decay. Non-strict size/alignment fallback can hide ABI-significant type differences if callers use it in contexts where exact type identity matters.

## `super`, Ivars, And Method Finish State

`get_super_receiver` constructs the receiver expression for `[super ...]` inside a method. On first use in a scope it declares a local `struct objc_super` variable named by `TAG_SUPER`, marks it used/read to avoid warnings, pushes and finishes the declaration, and records the current scope in `UOBJC_SUPER_scope`. It then builds a compound expression that assigns `_S.self = self`, assigns the runtime-specific superclass field using `runtime.get_class_super_ref` or `runtime.get_category_super_ref`, and returns `&_S`. Category handling checks that the interface has a superclass and casts the runtime category super reference to the field type. Outside method context it emits an error and returns `error_mark_node`.

`objc_clear_super_receiver` clears the cached `UOBJC_SUPER_decl` and scope marker when leaving the scope where the helper variable was declared. This prevents a stale declaration from being reused after scope exit.

`objc_finish_method_definition` marks method functions uninlinable, lets the C front end finish non-Objective-C++ functions, stores `METHOD_ENCODING` via `encode_method_prototype`, clears `objc_method_context`, and warns if `should_call_super_dealloc` survived to method end.

`objc_diagnose_private_ivar` emits an error when a private ivar name is referenced inside a method without another declaration hiding it. `objc_lookup_ivar` performs implicit ivar lookup only inside methods, recognizes `super` specially, honors class-method local lookup precedence, respects `-fno-local-ivars`, rejects inaccessible private ivars, warns when local declarations shadow instance ivars under `-Wshadow-ivar`/`-Wshadow`, and finally returns `build_ivar_reference`.

Unresolved cross-chunk reference: this chunk sets `should_call_super_dealloc` when starting `dealloc` and warns at finish, but the logic that clears it after observing an actual `[super dealloc]` send is earlier in the file. The ivar chain `objc_ivar_chain`, access checks, and `build_ivar_reference` are also earlier dependencies.

## Diagnostics And Pretty Printing

`gen_declaration`, `gen_type_name_0`, `gen_type_name`, and `gen_method_decl` render Objective-C declarations into the global fixed-size `errbuf`. They print types, pointer/array syntax, bit-field widths, protocol-qualified `id`/`Class` types, method return types, keyword segments, additional parameters, and ellipses.

`dump_interface` writes a simplified `@interface` representation to a `FILE *`, including superclass or category notation, ivars, instance methods, and class methods. A local FIXME explicitly notes heap overflow risk when generated method or ivar declarations exceed the fixed diagnostic buffer.

`objc_demangle` attempts to convert GCC Objective-C method symbols such as `_i_NSObject__class` into diagnostic names like `-[NSObject class]`, while accepting Darwin-style already-demangled names. It allocates with `XNEWVEC` and returns owned memory for successful demangling. The comments document ambiguity for original method names containing underscores; underscores in argument-bearing method names are generally treated as colons.

`objc_maybe_printable_name` uses `objc_demangle` for `FUNCTION_DECL`, returns selector/property names for Objective-C method and property decls, and otherwise returns `NULL`. `objc_printable_name` falls back to `DECL_NAME`.

Risk: diagnostic rendering uses shared mutable `errbuf` and string concatenation, so it is non-reentrant and vulnerable to overflow for very long declarations. `objc_demangle` can intentionally misrepresent methods whose original selector spelling contained underscores, a known limitation described in the source.

## Gimplification And Call Rewriting

`objc_rewrite_function_call` detects a `NOP_EXPR` around the address of a `FUNCTION_DECL` and rewrites the callee into `OBJ_TYPE_REF` using the first parameter as the dispatch object and a zero token. This supports calls through casts for Objective-C message send functions.

`objc_gimplify_property_ref` lowers a parsed `PROPERTY_REF` into its getter call. Missing getters produce an error and recover by replacing the expression with integer zero converted to the property type. Deprecated or unavailable getters trigger `warn_deprecated_use` or `error_unavailable_use`. In Objective-C++, aggregate-return getters may be wrapped in a `TARGET_EXPR`, so the helper extracts the underlying call for validation before replacing the property ref.

`objc_gimplify_expr` is the language gimplification hook. For `OBJ_TYPE_REF` wrapping the address of a direct `FUNCTION_DECL`, it gimplifies the receiver object into `pre_p` and gimplifies the function expression, ensuring postincrements in the receiver are emitted before the call rather than after the whole `OBJ_TYPE_REF`. For `PROPERTY_REF`, it calls the getter-lowering helper and then falls through to the C or C++ gimplifier. All other nodes are delegated to `c_gimplify_expr` or `cp_gimplify_expr`.

State dependencies include `flag_objc_nilcheck`, `PROPERTY_REF_*` payload fields built by parser/message code, and front-end gimplifier contracts for `pre_p`/`post_p`.

## Fast Enumeration Lowering

`build_fast_enumeration_state_template` creates the compiler's internal `struct __objcFastEnumerationState` with fields `state`, `itemsPtr`, `mutationsPtr`, and `extra[5]`. It uses Objective-C struct helpers and global type nodes such as `long_unsigned_type_node` and `objc_object_type`.

`objc_finish_foreach_loop` lowers `for (object in collection) body` into explicit temporaries, message sends, labels, gotos, and conditionals. It rejects Objective-C 1.0 mode, error operands, non-object iteration variables, and non-object collections using `objc_type_valid_for_messaging`. It chooses the compiler's internal fast-enumeration state type unless a visible `NSFastEnumerationState` type exists, in which case it uses that type or typedef original type without verifying layout.

The generated tree roughly:

- Creates temporaries for the collection, enumeration state, items array of 16 `id`s, and batch size.
- Evaluates the collection expression exactly once into `__objc_foreach_collection`.
- Initializes all state fields and `extra[0..4]` to zero/null.
- Sends `countByEnumeratingWithState:objects:count:` to fill the first batch.
- Sets the iteration object to `nil` when the first batch is empty.
- Otherwise records the mutation pointer value, emits a `next_batch` label and a nested binding for `__objc_foreach_index`.
- On each object, checks mutation pointer changes and calls `objc_enumeration_mutation(collection_expression)` if changed.
- Assigns the current item from `enum_state.itemsPtr[index]`, appends the user body, emits the supplied `continue_label`, increments the index, loops within the current batch, fetches another batch when exhausted, and eventually sets the object to `nil` and emits the supplied `break_label`.
- Adds the whole `BIND_EXPR` to the current statement stream with `add_stmt`.

The C path decays the `__objc_foreach_items` array before passing it to the message expression; Objective-C++ passes the array decl directly. `mark_exp_read` is called after assigning the collection expression to the temporary.

Risks: the mutation callback argument uses `collection_expression`, not the single-evaluated collection temporary, so the expression must already be safe to reuse or this may duplicate side effects depending on how earlier parsing represents it. The source includes a TODO to validate that `object_expression` is a declaration or lvalue, and another TODO to verify compatibility of a user-provided `NSFastEnumerationState` type. The lowering is goto-heavy and depends on parser-provided break/continue labels being correctly targeted.

## Object-Type Validation And Format Hooks

`objc_type_valid_for_messaging` accepts one-level pointer types whose pointee is `id`, optionally `Class`, an Objective-C record type with ObjC metadata, or a pointer with an `NSObject` attribute. It intentionally does not accept `NSObject **`, but allows `void *` with an `NSObject` attribute.

`objc_string_ref_type_p` supports format checking by recognizing pointer types whose pointee Objective-C type name starts with `NSString`. `objc_check_format_arg` is currently a no-op with explicitly undefined behavior.

## Tree-Code And Feature Registration

`objc_common_init_ts` calls `c_common_init_ts`, then marks Objective-C-specific declaration tree codes (`CLASS_METHOD_DECL`, `INSTANCE_METHOD_DECL`, `KEYWORD_DECL`, `PROPERTY_DECL`), common type nodes (`CLASS_INTERFACE_TYPE`, `PROTOCOL_INTERFACE_TYPE`, `CLASS_IMPLEMENTATION_TYPE`), and typed expression nodes (`MESSAGE_SEND_EXPR`, `PROPERTY_REF`) for GCC's tree streaming/GC/type-system metadata.

`objc_feature_info` stores a `__has_feature` identifier and an optional predicate. `objc_nonfragile_abi_p` returns true for the NeXT runtime ABI version 2 or later. `objc_common_register_features` registers `objc_default_synthesize_properties`, `objc_instancetype`, and conditionally `objc_nonfragile_abi` with `c_common_register_feature`.

## Dependencies

This chunk depends heavily on GCC core tree APIs (`build_decl`, `build2`, `build3`, `TREE_CODE`, `TREE_TYPE`, `DECL_*`, `TYPE_*`, `BIND_EXPR`, `COND_EXPR`, gimplification hooks, statement-list helpers, diagnostic APIs, and attribute APIs). It also depends on Objective-C macros and fields for class/protocol/method/property trees, runtime hook tables, and parser/runtime globals initialized in earlier chunks.

Important globals read or written here include `protocol_chain`, `objc_parmlist`, `objc_method_context`, `objc_implementation_context`, `implementation_template`, `method_slot`, `self_decl`, `should_call_super_dealloc`, `UOBJC_SUPER_decl`, `UOBJC_SUPER_scope`, `imp_list`, `objc_ivar_chain`, `errbuf`, `objc_fast_enumeration_state_template`, `objc_object_type`, `objc_instance_type`, `objc_selector_type`, `objc_super_template`, `objc_enumeration_mutation_decl`, `flag_objc1_only`, `flag_local_ivars`, `warn_shadow_ivar`, `warn_shadow`, `flag_objc_nilcheck`, `flag_next_runtime`, and `flag_objc_abi`.

## Unresolved Cross-Chunk References

- `lookup_protocol` starts before this chunk, and `add_protocol`/`check_that_protocol_is_defined` are immediately before the line range.
- Public parser entry points such as `objc_start_protocol` and `objc_start_method_definition` call `start_protocol` and `start_method_def` from earlier lines.
- Runtime setup earlier in the file calls `build_fast_enumeration_state_template` and initializes `objc_enumeration_mutation_decl`.
- The message-send path that clears `should_call_super_dealloc` after `[super dealloc]` is outside this chunk.
- Property-ref construction, ivar-reference construction, method/protocol lookup helpers, class/category lookup, and runtime hook implementations are outside this chunk.
- The final `#include "gt-objc-objc-act.h"` pulls generated GC/root metadata that is not visible in the source chunk.

