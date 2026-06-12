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
