# Research: sources/gcc/gcc/attribs.h

## Purpose
`attribs.h` declares GCC's public attribute-handling interface. It exposes the main APIs for applying, registering, querying, merging, and comparing attributes on trees, plus inline helpers that normalize attribute spelling and lookup across GNU and C++11 forms. It also defines the `attr_access` structure used to decode `access`-attribute metadata for function parameters.

## Important APIs/data structures
- `scoped_attribute_specs` groups an attribute namespace string with an `array_slice<const attribute_spec>`, matching the implementation-side registry in `attribs.cc`.
- Core exported routines include `init_attributes()`, `free_attr_data()`, `lookup_attribute_spec()`, `decl_attributes()`, `build_type_attribute_variant()`, `build_decl_attribute_variant()`, `build_type_attribute_qual_variant()`, `merge_attributes()`, `merge_decl_attributes()`, `merge_type_attributes()`, `remove_attribute()`, and comparison helpers such as `attribute_value_equal()` and `comp_type_attributes()`.
- Namespace and spelling helpers include `canonicalize_attr_name(...)`, `cmp_attribs(...)`, `is_attribute_p(...)`, `is_attribute_namespace_p(...)`, `lookup_attribute(...)`, and `lookup_attribute_by_prefix(...)`. These provide a shared contract for callers to use canonical attribute names without `__name__` wrappers.
- Multiversioning and alias-related exports include `sorted_attr_string()`, `make_dispatcher_decl()`, `is_function_default_version()`, `functions_b_resolvable_from_a()`, `decls_mismatched_attributes()`, and `maybe_diag_alias_attributes()`.
- `attr_access` stores the parsed internal representation of an `access` attribute: source substring bounds, referenced pointer and size arguments, optional VLA-bound metadata, access mode, and flags describing internally synthesized or `static` array forms.
- `rdwr_map` is a `hash_map` from argument index to `attr_access`, with population/query helpers `init_attr_rdwr_indices()` and `get_parm_access()`.

## Control flow
- This header mainly defines interfaces and inline wrappers rather than end-to-end execution. The highest-traffic inline path is `lookup_attribute(...)`, which precomputes string lengths, enforces canonical spelling under checking builds, fast-paths `NULL_TREE`, and then dispatches to the out-of-line `private_lookup_attribute(...)`.
- `canonicalize_attr_name(...)` has both string and `tree` overloads. It strips double-leading and double-trailing underscores, allowing callers and debugging assertions to compare canonical names regardless of GNU source spelling.
- `lookup_attribute_by_prefix(...)` scans a list iteratively and stops at the first attribute whose identifier starts with the requested prefix, supporting partial matching for families of attributes.
- `attr_access::from_mode_char()` converts the internal character encoding of access modes into the public `access_mode` enum and treats any unknown code as unreachable.
- Other control flow is delegated to `attribs.cc`, where the declared routines implement attribute registration, application, compatibility checks, and diagnostics.

## Dependencies
- The header depends on GCC tree and attribute infrastructure types such as `tree`, `const_tree`, `attribute_spec`, `access_mode`, `array_slice`, `vec`, and `hash_map`, which come from headers included transitively before `attribs.h`.
- Inline helpers rely on identifier-tree APIs such as `IDENTIFIER_POINTER`, `IDENTIFIER_LENGTH`, and `get_identifier_with_length()`.
- `attr_access` uses GCC string and pretty-print adjacent types such as `std::string`, `tree`, and `HOST_WIDE_INT`.

## Integration points
- Front ends, middle-end passes, and targets include this header to manipulate attributes uniformly rather than poking directly at `TREE_PURPOSE`, `TREE_VALUE`, `DECL_ATTRIBUTES`, or `TYPE_ATTRIBUTES`.
- Plugin and target registration code use `register_scoped_attributes()` and the `scoped_attribute_specs` contract to add namespaces of attributes.
- Declaration processing code calls `decl_attributes()` during parsing, semantic analysis, or later transformations when attributes need to be applied or merged.
- Static analysis, diagnostics, and optimization components can use `attr_access`, `init_attr_rdwr_indices()`, and `get_parm_access()` to interpret read/write/size contracts encoded in function attributes.

## Risks
- The header assumes callers use canonical attribute names such as `foo`, not `__foo__`. Checking builds assert this contract, but non-checking builds can still suffer from inconsistent lookup behavior if callers violate it.
- Many helpers are thin wrappers around tree-list conventions that are easy to misuse if the caller passes malformed attributes or the wrong namespace semantics, especially for GNU versus C++11 scoped attributes.
- `attr_access` encodes a compact internal string format for `access` metadata. Callers that depend on that format indirectly may be fragile if the encoding evolves.
- Because `attribs.h` is a shared interface, changes here can ripple across front ends, targets, plugins, and middle-end passes with broad rebuild and compatibility impact.

## Test/build signals
- Several inline helpers include `gcc_checking_assert` or `gcc_unreachable`, so checking builds validate canonical-name and mode-decoding assumptions early.
- The declarations mirror functions with dense diagnostics and selftests in `attribs.cc`, so build/test confidence depends heavily on integration with GCC bootstrap and testsuite coverage rather than standalone unit tests.
- The presence of both inline and out-of-line lookup paths suggests attention to compiler binary size and hot-path performance, which is itself a build-time design signal for frequently used APIs.
